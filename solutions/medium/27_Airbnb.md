# System Design: Airbnb (Property Listing, Booking, Search)

## 1. Requirements Clarification

### Functional Requirements (FRs)
- Property listing creation and management by hosts
- Advanced search with filters: location, dates, price, amenities, property type
- Availability calendar management (block dates, pricing)
- Booking request and reservation management
- Guest reviews and ratings system
- Payment processing and host payouts
- Messaging between hosts and guests
- Search ranking by relevance, price, reviews
- Location-based discovery with map view
- Host acceptance/cancellation of bookings

### Non-Functional Requirements (NFRs)
- **Availability**: 99.95% uptime
- **Latency**: Search < 800ms P99, map load < 1s, booking confirmation < 2s
- **Consistency**: Strong consistency for bookings/payments, eventual for reviews
- **Throughput**: 200M DAU, 5M concurrent users, 100K booking requests/day
- **RPS**: 150K RPS (search 50K, booking 10K, messaging 30K, browse 60K)
- **Storage**: 10M listings, 100M reviews, 500M bookings (lifetime)

### Out of Scope
- Fraud/Trust scoring (separate service)
- Regulatory compliance (different regions)
- Host experience (separate UX stream)
- Safety features (background checks handled separately)
- Payout settlement (third-party)

---

## 2. Back-of-the-Envelope Estimation

### Scale & Traffic
- **Active Listings**: 10M properties worldwide
- **DAU**: 200M users (mix of searchers/bookers)
- **Concurrent Users (Peak)**: 5M (evening/weekend)
- **Booking Requests/Day**: 100K → 1.2 RPS (mostly async)
- **Requests Per Second (RPS)**:
  - Search: 50K RPS
  - Browse/map: 60K RPS
  - Booking/messaging: 20K RPS
  - Admin/hosting: 10K RPS
  - **Total: ~150K RPS**

### Storage Estimation

| Component | Quantity | Size | Total |
|-----------|----------|------|-------|
| Property Listings | 10M listings | 500KB metadata | 5TB |
| Property Images | 10M × 50 images | 2MB avg | 1PB |
| Reviews | 100M reviews | 5KB | 500GB |
| Bookings (lifetime) | 500M bookings | 10KB | 5TB |
| Availability/Calendar | 10M × 2 years | 500 bytes | 10TB |
| Messages | 1B messages | 2KB | 2TB |
| User Profiles | 500M users | 5KB | 2.5TB |
| **Total Database** | — | — | **~40TB** |
| **Object Storage** | — | — | **~1PB** |
| **Cache** | — | — | **500GB** |

### Bandwidth Estimation
- **Search results**: 50K RPS × 200KB = 10 Gbps
- **Image delivery**: 50K RPS × 500KB = 25 Gbps
- **Booking flow**: 10K RPS × 1MB = 10 Gbps
- **Total**: ~50 Gbps baseline, 150 Gbps peak

### Search Volume & Distribution
- **Daily searches**: 200M DAU × 0.3 avg searches = 60M searches/day
- **Peak rate**: 60M / 16 hours = 4.2K searches/sec
- **Booking peak**: 100K bookings × 10 check-ins per day = 1M per day
- **Concurrent sessions**: 5M users × 2-3 properties viewed = 10M active sessions

---

## 3. API Design

### REST Endpoints

#### Search & Discovery
```
GET /api/v1/search
- Query Params:
  - location: "San Francisco, CA" (required)
  - check_in: "2024-04-01" (required)
  - check_out: "2024-04-05"
  - guests: 2
  - price_min: 100, price_max: 500
  - room_type: "entire_home" | "private_room" | "shared_room"
  - amenities: "wifi,kitchen,parking" (comma-separated)
  - sort: "relevance" | "price" | "rating"
  - offset: 0
  - limit: 20

- Response: {
    listings: [{
      id, title, description, price_per_night,
      latitude, longitude, rating, review_count,
      image_url, property_type, room_count,
      availability_start, availability_end,
      host_id, response_rate
    }],
    total_count, next_offset,
    filter_options: { price_range, amenities, room_types }
  }

GET /api/v1/search/map
- Query Params: location, check_in, check_out, guests
- Response: {
    listings: [{
      id, latitude, longitude, price_per_night, rating
    }],
    bounds: { north_lat, south_lat, east_lng, west_lng }
  }

GET /api/v1/listings/:id
- Response: {
    id, title, description, property_type,
    host: { id, name, response_rate, verified },
    pricing: { price_per_night, cleaning_fee, service_fee },
    availability: { start_date, end_date },
    images: [{ url, alt_text }],
    amenities: [...],
    reviews: [{
      id, author, rating, content, date, verified_stay
    }],
    cancellation_policy, house_rules,
    calendar: [{ date, status: "available|blocked|booked", price }]
  }

GET /api/v1/listings/:id/availability
- Query Params: start_date, end_date
- Response: {
    dates: [{
      date, available, price_per_night, min_nights
    }]
  }
```

#### Bookings
```
POST /api/v1/bookings/check-availability
- Request: {
    listing_id, check_in, check_out,
    guests, property_type
  }
- Response: {
    available: true|false,
    price_details: {
      price_per_night, nights,
      subtotal, cleaning_fee, service_fee,
      taxes, total
    },
    availability_windows: [{ start, end, available: true }]
  }

POST /api/v1/bookings
- Request: {
    listing_id, check_in, check_out,
    guests, email, special_requests,
    payment_method_id
  }
- Response: {
    booking_id, reservation_code,
    status: "pending_host_acceptance" | "confirmed",
    confirmations: [{ type: "host_acceptance" | "guest_confirmation", at }],
    total_price
  }

GET /api/v1/bookings/:id
- Response: {
    id, listing_id, guest_id, host_id,
    check_in, check_out, guests,
    status: "pending|confirmed|checked_in|completed|cancelled",
    price_details: {...},
    messages_with_host: [{...}],
    checkout_url, review_url
  }

POST /api/v1/bookings/:id/cancel
- Request: { reason }
- Response: { cancellation_id, refund_amount, reason }

GET /api/v1/bookings/:id/requirements
- Response: {
    rules: [ "no_smoking", "no_parties" ],
    check_in_instructions, house_rules,
    host_information: { name, check_in_time }
  }
```

#### Host Listings Management
```
POST /api/v1/listings
- Create listing
- Request: {
    title, description, property_type,
    room_type, accommodates, bedrooms, bathrooms,
    address, latitude, longitude,
    amenities: [...],
    price_per_night, currency
  }
- Response: { listing_id, status: "draft" }

PUT /api/v1/listings/:id
- Update listing

GET /api/v1/listings/:id/calendar
- Get availability calendar
- Response: {
    dates: [{
      date, available, price, min_nights, blocked_reason
    }]
  }

PUT /api/v1/listings/:id/calendar
- Batch update calendar
- Request: {
    updates: [{
      date, available: true|false,
      price: 150, min_nights: 2
    }]
  }

POST /api/v1/listings/:id/images
- Upload images
- Multipart form: images

POST /api/v1/bookings/:id/accept-request
- Host accepts booking request
- Response: { status: "confirmed" }

POST /api/v1/bookings/:id/reject-request
- Host rejects booking
- Request: { reason }
- Response: { status: "rejected" }
```

#### Reviews
```
POST /api/v1/bookings/:id/review
- Create review
- Request: {
    rating: 1-5, title, content,
    categories: {
      cleanliness, communication, accuracy,
      location, check_in, value
    }
  }
- Response: { review_id, status: "pending_moderation" }

GET /api/v1/listings/:id/reviews
- List reviews for property
- Response: {
    reviews: [...],
    summary: {
      avg_rating, rating_distribution,
      most_mentioned_amenities
    }
  }
```

#### Messaging
```
GET /api/v1/conversations
- List all user conversations
- Response: {
    conversations: [{
      id, other_party: { id, name, image },
      listing_id, last_message,
      unread_count, last_message_at
    }]
  }

GET /api/v1/conversations/:id
- Get conversation messages
- Response: {
    messages: [{
      id, author_id, content, created_at, read_at
    }],
    participants: [...]
  }

POST /api/v1/conversations/:id/messages
- Send message
- Request: { content }
- Response: { message_id, created_at }
```

---

## 4. Data Model / Schema Design

### Database Choice
- **Primary DB**: PostgreSQL (strong consistency for bookings, listings)
- **Search**: Elasticsearch (full-text search, geo queries)
- **Geospatial Index**: PostGIS (location-based queries)
- **Time-Series**: TimescaleDB (availability calendar, analytics)
- **Cache**: Redis (search results, availability, sessions)
- **Reviews/Analytics**: Cassandra (high write volume)
- **Messages**: DynamoDB/Cassandra (horizontal scaling)
- **Object Storage**: S3 (images, documents)

### Schema Design

#### Users Table
```sql
CREATE TABLE users (
  id BIGINT PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  phone VARCHAR(20),
  password_hash VARCHAR(255),
  first_name VARCHAR(255),
  last_name VARCHAR(255),
  profile_image_url TEXT,
  user_type VARCHAR(50),  -- "guest" or "host" or "both"
  verification_status VARCHAR(50),
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  INDEX idx_email(email),
  INDEX idx_verification(verification_status)
);
```

#### Listings Table
```sql
CREATE TABLE listings (
  id BIGINT PRIMARY KEY,
  host_id BIGINT NOT NULL,
  title VARCHAR(255) NOT NULL,
  description TEXT,
  property_type VARCHAR(100),
  room_type VARCHAR(50),
  accommodates INT,
  bedrooms INT,
  bathrooms FLOAT,
  address TEXT,
  latitude FLOAT NOT NULL,
  longitude FLOAT NOT NULL,
  price_per_night DECIMAL(10,2),
  cleaning_fee DECIMAL(10,2),
  service_fee DECIMAL(10,2),
  cancellation_policy VARCHAR(50),
  rating FLOAT,
  review_count INT,
  status VARCHAR(50),
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  FOREIGN KEY (host_id) REFERENCES users(id),
  INDEX idx_host(host_id),
  INDEX idx_property_type(property_type),
  INDEX idx_geo(latitude, longitude) USING GIST
);
```

#### Listings_Amenities Table
```sql
CREATE TABLE listings_amenities (
  listing_id BIGINT,
  amenity_id INT,
  PRIMARY KEY (listing_id, amenity_id),
  FOREIGN KEY (listing_id) REFERENCES listings(id),
  INDEX idx_amenity(amenity_id)
);

CREATE TABLE amenities (
  id INT PRIMARY KEY,
  name VARCHAR(100),
  category VARCHAR(50)
);
```

#### Bookings Table
```sql
CREATE TABLE bookings (
  id BIGINT PRIMARY KEY,
  listing_id BIGINT NOT NULL,
  guest_id BIGINT NOT NULL,
  host_id BIGINT NOT NULL,
  check_in DATE NOT NULL,
  check_out DATE NOT NULL,
  guest_count INT,
  status VARCHAR(50),
  price_per_night DECIMAL(10,2),
  subtotal DECIMAL(10,2),
  cleaning_fee DECIMAL(10,2),
  service_fee DECIMAL(10,2),
  taxes DECIMAL(10,2),
  total_price DECIMAL(10,2),
  cancellation_policy VARCHAR(50),
  cancellation_deadline TIMESTAMP,
  created_at TIMESTAMP,
  host_accepted_at TIMESTAMP,
  guest_confirmed_at TIMESTAMP,
  checked_in_at TIMESTAMP,
  checked_out_at TIMESTAMP,
  cancelled_at TIMESTAMP,
  cancellation_reason TEXT,
  FOREIGN KEY (listing_id) REFERENCES listings(id),
  FOREIGN KEY (guest_id) REFERENCES users(id),
  FOREIGN KEY (host_id) REFERENCES users(id),
  INDEX idx_guest(guest_id),
  INDEX idx_host(host_id),
  INDEX idx_listing(listing_id),
  INDEX idx_status(status),
  INDEX idx_dates(check_in, check_out)
);
```

#### Availability Calendar Table (TimescaleDB)
```sql
CREATE TABLE availability_calendar (
  listing_id BIGINT NOT NULL,
  date DATE NOT NULL,
  available BOOLEAN,
  price_per_night DECIMAL(10,2),
  min_nights INT DEFAULT 1,
  max_nights INT DEFAULT 365,
  blocked_reason VARCHAR(100),
  updated_at TIMESTAMP,
  PRIMARY KEY (listing_id, date),
  INDEX idx_listing_date(listing_id, date)
) PARTITION BY RANGE (date);

-- TimescaleDB hypertable
SELECT create_hypertable('availability_calendar', 'date');
SELECT add_retention_policy('availability_calendar', INTERVAL '3 years');
```

#### Reviews Table (Cassandra for high write volume)
```sql
CREATE TABLE reviews (
  listing_id BIGINT,
  review_id UUID,
  guest_id BIGINT,
  booking_id BIGINT,
  rating INT,
  title TEXT,
  content TEXT,
  cleanliness_rating INT,
  communication_rating INT,
  accuracy_rating INT,
  location_rating INT,
  check_in_rating INT,
  value_rating INT,
  verified_stay BOOLEAN,
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  PRIMARY KEY (listing_id, created_at DESC, review_id)
);
```

#### Messages Table (DynamoDB/Cassandra)
```sql
CREATE TABLE messages (
  conversation_id UUID,
  timestamp BIGINT,
  message_id UUID,
  sender_id BIGINT,
  recipient_id BIGINT,
  content TEXT,
  read_at TIMESTAMP,
  PRIMARY KEY (conversation_id, timestamp)
);

CREATE TABLE conversations (
  conversation_id UUID PRIMARY KEY,
  listing_id BIGINT,
  user_a_id BIGINT,
  user_b_id BIGINT,
  created_at TIMESTAMP,
  last_message_at TIMESTAMP,
  user_a_unread INT,
  user_b_unread INT
);
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌──────────────────────────────────────────────────────┐
│                   CLIENT LAYER                        │
│         (Web, iOS App, Android App, Admin)            │
└─────────────────┬──────────────────────────────────┬─┘
                  │ HTTPS                            │
          ┌───────▼────────┐                  ┌──────▼───────┐
          │ CDN/Cache      │                  │  API Gateway │
          │ (CloudFront)   │                  │   (AWS ALB)  │
          │ Images, JS     │                  │ + Auth, Rate │
          │ CSS, Maps      │                  │ Limiting     │
          └────────────────┘                  └──────┬───────┘
                                                     │
        ┌─────────────────────┬────────────────────────┼──────────┐
        │                     │                        │          │
    ┌───▼──────┐      ┌──────▼──────┐         ┌───────▼───┐  ┌──▼──┐
    │ Search   │      │   Booking   │         │ Messaging │  │Admin│
    │ Service  │      │   Service   │         │ Service   │  │API  │
    │(50 svcs) │      │ (50 svcs)   │         │(40 svcs)  │  │     │
    └───┬──────┘      └──────┬──────┘         └───────┬───┘  └──┬──┘
        │                    │                        │         │
    ┌───▼────────────────────▼────────────┬───────────▼─────────┘
    │                                      │
┌───▼──────────┐  ┌─────────────────────┐ │
│ PostgreSQL   │  │   Search (ES)       │ │
│ - Listings   │  │ - Full-text index   │ │
│ - Bookings   │  │ - Geo queries       │ │
│ - Users      │  │ - Faceted search    │ │
│ - Reviews    │  │ 15-node cluster     │ │
│ 10-node rep  │  └─────────────────────┘ │
│              │                           │
│ PostGIS      │  ┌──────────────────────┤
│ Geo indexes  │  │ Redis Cache          │
│              │  │ - Search results     │
└──────────────┘  │ - Listings cache     │
                  │ - Sessions           │
                  │ - Availability       │
                  │ 20 nodes, 500GB      │
                  └──────────────────────┘

┌──────────────────────────────────────────┐
│   Supporting Services                     │
│  - Review moderation (ML)                 │
│  - Pricing optimization (ML)              │
│  - Recommendation engine                  │
│  - Message delivery (Kafka)                │
│  - Webhook dispatcher                     │
│  - Analytics aggregation                  │
│  - Payment processing (third-party)       │
└──────────────────────────────────────────┘

Object Storage:
┌──────────────────────────────────────────┐
│  S3 (Multi-region)                        │
│  - Property images: 1PB                   │
│  - User avatars                           │
│  - Documents (IDs, etc.)                  │
│  - Backup archives                        │
└──────────────────────────────────────────┘
```

### Component Table

| Component | Technology | Purpose | Scale |
|-----------|-----------|---------|-------|
| Search Service | Node.js/Go | Query, filtering, sorting | 50-100 instances |
| Booking Service | Java | Reserve, confirm, payment | 50-100 instances |
| Messaging Service | Go | Send/receive messages | 40-60 instances |
| Host Management | Node.js | Listing management, pricing | 30-40 instances |
| Review Service | Node.js | Create, moderate, display | 20-30 instances |
| Search Engine | Elasticsearch | Full-text, geo, facets | 15-node cluster |
| Primary DB | PostgreSQL | Bookings, listings, strong consistency | 10-node + replicas |
| Calendar DB | TimescaleDB | Availability, time-series | 5-node cluster |
| Reviews DB | Cassandra | High write volume, analytics | 8-node cluster |
| Messages DB | DynamoDB | Low-latency messaging | On-demand scaling |
| Cache | Redis Cluster | Search results, sessions, calendar | 20 nodes, 500GB |
| Recommendation Engine | Spark + Python | Personalized recommendations | Batch daily |
| Payment Gateway | Stripe/PayPal | PCI-compliant payments | Third-party |
| CDN | CloudFront | Images, assets, maps | 200+ POPs globally |

### Core Workflow with Sequence Diagram

```mermaid
sequenceDiagram
    participant Guest as Guest
    participant Web as Web Client
    participant API as API Gateway
    participant SearchSvc as Search Service
    participant Cache as Redis
    participant SearchDB as Elasticsearch
    participant DB as PostgreSQL
    participant BookingSvc as Booking Service
    participant Payment as Payment Gateway

    Guest->>Web: Search "Beachfront in Miami"
    Web->>API: GET /search?location=Miami&check_in=2024-04-01&guests=2
    API->>SearchSvc: Route to search
    SearchSvc->>Cache: GET search:{location}:{dates}:{filters}

    alt Cache Hit (1 hour TTL)
        Cache-->>SearchSvc: Cached results
    else Cache Miss
        SearchSvc->>SearchDB: Query listings
        Note over SearchDB: Full-text search on title/desc<br/>Geo filter: radius 15km<br/>Facet: price, amenities
        SearchDB->>DB: Get pricing for dates
        DB-->>SearchSvc: Listings + prices
        SearchSvc->>Cache: Cache results (1 hour)
    end

    SearchSvc-->>API: { listings, total_count, filters }
    API-->>Web: Paginated results

    Guest->>Web: Click on listing
    Web->>API: GET /listings/:id
    API->>SearchSvc: Fetch listing details
    SearchSvc->>Cache: GET listing:{id}
    alt Cache Hit (6 hour TTL)
        Cache-->>SearchSvc: Full details
    else Cache Miss
        SearchSvc->>DB: SELECT FROM listings, reviews, amenities
        DB-->>SearchSvc: Details + reviews + images
        SearchSvc->>Cache: Cache (6 hours)
    end
    SearchSvc-->>API: Listing details

    Guest->>Web: Check availability
    Web->>API: POST /bookings/check-availability
    API->>BookingSvc: Validate
    BookingSvc->>Cache: GET availability:{listing}:{dates}
    alt Cache Hit
        Cache-->>BookingSvc: Availability
    else Cache Miss
        BookingSvc->>DB: Query calendar table (TimescaleDB)
        DB-->>BookingSvc: Dates + prices
        BookingSvc->>Cache: Cache (15 min TTL)
    end
    BookingSvc->>BookingSvc: Calculate total (price×nights + fees)
    BookingSvc-->>API: { available, total_price, breakdown }

    Guest->>Web: Click "Book"
    Web->>API: POST /bookings {listing, dates, payment_token}
    API->>BookingSvc: Create booking
    BookingSvc->>DB: BEGIN TRANSACTION
    BookingSvc->>DB: INSERT INTO bookings (status='pending_acceptance')
    BookingSvc->>DB: UPDATE availability SET booked=true
    BookingSvc->>DB: COMMIT
    BookingSvc->>Payment: Charge card (payment_token)
    Payment-->>BookingSvc: { transaction_id, status: success }
    BookingSvc->>DB: UPDATE bookings SET payment_confirmed=true

    par Async Processing
        BookingSvc->>Kafka: emit booking.created event
        Kafka->>HostSvc: Host receives booking request
        HostSvc->>DB: Host can accept/decline
    and
        Kafka->>MessageSvc: Create message conversation
        MessageSvc->>Guest: "Booking request sent"
    and
        Kafka->>Analytics: Track conversion
    end

    BookingSvc-->>API: { booking_id, status, confirmation }
    API-->>Web: Booking confirmed (pending host)

    HostSvc->>API: Host accepts booking
    API->>BookingSvc: Update booking
    BookingSvc->>DB: UPDATE bookings SET status='confirmed'
    BookingSvc->>Kafka: emit booking.confirmed
    Kafka->>Guest: Send confirmation email
```

### Core Workflow - Step by Step

1. **Search & Discovery**
   - Guest enters location, dates, guests
   - API Gateway routes to Search Service
   - Service checks Redis cache (1-hour TTL)
   - If miss, queries Elasticsearch with:
     - Geo filter (within radius of location)
     - Date range filter (availability)
     - Faceted search (price, amenities)
   - Returns paginated results with images, ratings
   - Results cached for 1 hour

2. **Listing Details**
   - Guest clicks property
   - Searches for full details from cache (6-hour TTL)
   - If miss, queries PostgreSQL + Elasticsearch
   - Aggregates: description, amenities, reviews, images, host info
   - Calendar fetched from TimescaleDB for date range
   - Recommendations generated (similar listings)

3. **Availability Check**
   - Guest selects dates
   - Booking Service queries availability calendar (TimescaleDB)
   - Cached in Redis (15-minute TTL per listing-date combo)
   - Returns detailed pricing breakdown
   - Checks host's cancellation policy, minimum nights

4. **Booking Creation**
   - Guest enters payment details + special requests
   - Booking Service creates record in PostgreSQL (status='pending_acceptance')
   - Charges payment via PCI-compliant gateway (Stripe)
   - On success, publishes booking.created event to Kafka
   - Calendar marked as "booked"
   - Host notified of booking request

5. **Host Response**
   - Host receives notification
   - Can accept or decline within 24 hours
   - If accepted, status → "confirmed"
   - Guest receives confirmation email
   - If declined, guest refunded (per policy)

6. **Review & Rating**
   - After checkout, guest can leave review
   - Review posted to Cassandra (high write throughput)
   - Moderated for offensive content (async ML job)
   - Aggregated rating recalculated
   - Displayed in listing (within 30 seconds)

7. **Messaging**
   - During booking, guest/host can message
   - Messages stored in DynamoDB (fast, distributed)
   - Instant delivery via WebSocket or polling
   - Read receipts tracked
   - Messages archived for 2 years

---

## 6. Deep Dive

### 6.1 Geospatial Search with PostGIS

#### Problem
- Search properties by location (within radius)
- Rank by distance and relevance
- Support map view with bounding box
- Handle 50K RPS search queries

#### Trade-offs

| Approach | Pros | Cons |
|----------|------|------|
| **Database queries (PostGIS)** | ACID consistency, simple | Slow for massive datasets, complex aggregation |
| **Elasticsearch Geo Plugin** (chosen + hybrid) | Fast, scales, faceting | Eventual consistency, extra system |
| **Google Maps API** | Managed, reliable | Cost, API rate limits, latency |

#### Implementation
```
PostGIS Indexing:

CREATE INDEX idx_listings_geo ON listings
USING GIST (ST_MakePoint(longitude, latitude));

Query Example (search radius):
SELECT id, title, price, ST_Distance(
  ST_MakePoint(longitude, latitude),
  ST_MakePoint(-80.1918, 25.7617)  -- Miami coordinates
) AS distance_m
FROM listings
WHERE ST_DWithin(
  ST_MakePoint(longitude, latitude),
  ST_MakePoint(-80.1918, 25.7617),
  15000  -- 15 km radius
)
AND check_in NOT IN (SELECT check_in FROM bookings...)
ORDER BY distance_m
LIMIT 50;

Elasticsearch Geo Filter:
POST /listings/_search
{
  "query": {
    "bool": {
      "must": [
        {
          "geo_distance": {
            "distance": "15km",
            "location": {
              "lat": 25.7617,
              "lon": -80.1918
            }
          }
        },
        {
          "term": { "status": "active" }
        }
      ]
    }
  },
  "aggs": {
    "prices": { "histogram": { "field": "price", "interval": 50 } },
    "room_types": { "terms": { "field": "room_type" } }
  }
}

Hybrid Approach:
1. Elasticsearch for full-text search + geo (fast)
2. PostgreSQL + PostGIS for availability check (accurate)
3. Cache results for 1 hour (reduce both)

Performance:
  - Geo query on Elasticsearch: < 100ms
  - Availability filter on PostgreSQL: < 50ms
  - Total: < 200ms P95
```

---

### 6.2 Availability Calendar & Pricing

#### Problem
- 10M listings × 365 days = 3.6B calendar entries/year
- Hosts need flexible pricing (vary by date)
- Dynamic pricing based on demand
- Sub-second availability queries

#### Trade-offs

| Approach | Pros | Cons |
|----------|------|------|
| **PostgreSQL (dense rows)** | Simple, ACID | Massive table scans, slow for bulk updates |
| **TimescaleDB (time-series)** (chosen) | Compressed, fast range queries, partitioned | Limited to Postgres-compatible features |
| **DynamoDB** | Horizontal scale, fast | Eventually consistent, expensive at scale |
| **Caching only (Redis)** | Fast | No durability, complex invalidation |

#### Implementation
```
TimescaleDB Optimization:

1. Hypertable Partitioning:
   SELECT create_hypertable('availability_calendar', 'date');
   Partitions: monthly (12 per year × 10 years = 120)

2. Compression:
   ALTER TABLE availability_calendar SET (
     timescaledb.compress,
     timescaledb.compress_orderby='listing_id,date DESC'
   );
   Compression ratio: 10:1 (saves 90% storage)

3. Batch Updates:
   -- Host bulk-updates availability (e.g., set all dates for summer)
   INSERT INTO availability_calendar (listing_id, date, available, price)
   SELECT listing_id, date, true, 200
   FROM generate_series('2024-06-01'::date, '2024-08-31', '1 day') AS date
   WHERE listing_id = 12345
   ON CONFLICT (listing_id, date) DO UPDATE
   SET available=true, price=200;

   Time: < 100ms (vs PostgreSQL 5+ seconds)

4. Range Queries:
   SELECT * FROM availability_calendar
   WHERE listing_id = 12345
   AND date BETWEEN '2024-04-01' AND '2024-04-30'
   ORDER BY date;

   Time: < 10ms (compressed + partitioned)

5. Cache Strategy:
   Cache availability for popular listings:
     - Top 1% listings: 90-day window in Redis
     - Others: on-demand query + 15-min cache

   Cache key: availability:{listing_id}:{start}:{end}
   TTL: 15 minutes (frequent updates)

6. Dynamic Pricing:
   ML model predicts demand → adjusts prices hourly
   Updates via UPSERT (not full re-write)

   UPDATE availability_calendar
   SET price = 250
   WHERE listing_id = 12345
   AND date = '2024-04-15'
   AND demand_score > 0.8;
```

---

### 6.3 Booking Consistency & Payment Handling

#### Problem
- Overbooking: two guests book same dates simultaneously
- Payment failure: need rollback without losing data
- Tax/fee calculation: varies by location
- Cancellation policy: varies by listing/booking time

#### Trade-offs

| Approach | Pros | Cons |
|----------|------|------|
| **Pessimistic Locking** | Prevents overbooking | Slow, contention, poor UX |
| **Optimistic Locking (MVCC)** | Fast, good concurrency | Complex conflict handling |
| **ACID Transactions** (chosen) | Strong consistency, simple | Single-point bottleneck |

#### Implementation
```
Booking Flow (ACID):

TRANSACTION:
  1. Check availability (FOR UPDATE lock)
     SELECT * FROM availability_calendar
     WHERE listing_id = ? AND date BETWEEN ? AND ?
     FOR UPDATE;

  2. Verify not already booked
     SELECT COUNT(*) FROM bookings
     WHERE listing_id = ? AND status IN ('confirmed', 'checked_in')
     AND (check_in, check_out) OVERLAP (?, ?);

  3. Calculate final price
     subtotal = price_per_night × nights
     cleaning_fee = listing.cleaning_fee
     service_fee = subtotal × 0.15  -- Airbnb takes 15%
     taxes = calculate_taxes(location, subtotal)
     total = subtotal + cleaning_fee + service_fee + taxes

  4. Reserve availability
     INSERT INTO availability_calendar
     (listing_id, date, available, booked_by_booking_id)
     VALUES (?, ?, false, booking_id)
     ON CONFLICT DO UPDATE...

  5. Create booking record
     INSERT INTO bookings
     (listing_id, guest_id, host_id, check_in, check_out,
      status, total_price)
     VALUES (...)

  6. Process payment
     response = stripe.charges.create(
       amount_cents = int(total * 100),
       currency = 'usd',
       source = payment_token_id,
       idempotency_key = booking_id  -- Retry safety
     )

  7. Update payment status
     UPDATE bookings SET payment_status = 'confirmed'
     WHERE id = ?

COMMIT or ROLLBACK;

Isolation Level: SERIALIZABLE
  - Strongest consistency
  - Prevents all anomalies
  - Performance impact: < 5% (good sharding helps)

Overbooking Prevention:
  - Row-level locking prevents simultaneous updates
  - If dates overlap, second transaction aborts
  - Guest receives error: "Dates no longer available"
  - Retry logic offers nearby dates

Payment Handling:
  - Separate payment table (audit trail)
  - Idempotency: same booking_id = same charge
  - Allows safe retries on network errors
  - Stripe webhook confirms actual charge

Cancellation Refund:
  refund_percentage = calculate_refund(
    cancellation_policy,
    days_before_checkin
  )
  refund_amount = total_price × refund_percentage
  stripe.refunds.create(charge_id, amount_cents=refund_amount)
  UPDATE bookings SET refund_amount, status = 'cancelled'
```

---

## 7. Scalability & Performance

### Search Scaling
```
Elasticsearch Cluster:
  - 15 data nodes + 3 master nodes
  - 10 shards per index (distributed)
  - 2 replicas (HA)
  - Query distribution: parallel across shards

  Capacity per node:
    - Index size: ~50GB
    - QPS: ~5K
    - 15 nodes × 5K = 75K QPS (covers 50K RPS search)

Geo Indexing:
  - PostGIS spatial index on PostgreSQL
  - Elasticsearch geo plugin for fast filtering
  - Hybrid: ES for filtering, PostgreSQL for verification
```

### Booking Scaling
```
Database Partitioning:
  - Bookings table: partition by check_in date
  - Each partition: monthly (12 per year)
  - Enables: drop old partitions, parallel scans

Write Scaling:
  - Booking Service: 50-100 instances
  - Each handles 100-200 booking creates/sec
  - Max: 50 instances × 200 req = 10K RPS (matches)
  - Sharding: by guest_id (load distribution)

Read Scaling:
  - Read replicas: 3 standby nodes
  - Booking status queries → replicas
  - Analytics queries → separate OLAP cluster
```

### Cache Scaling
```
Redis Cluster:
  - 20 nodes with consistent hashing
  - 25GB per node = 500GB total
  - Hit ratio: 85% (search results, listing details)

  Hot data:
    - Top 1% listings: frequently accessed
    - Recent searches: 1-hour window
    - Availability for 100K active bookings
```

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios

| Scenario | Impact | Mitigation |
|----------|--------|-----------|
| **DB primary down** | Bookings blocked (10K RPS) | Failover to replica (30s), circuit breaker |
| **Elasticsearch down** | Search broken (50K RPS) | Fallback to cached results + browsing by category |
| **Cache node down** | Cache misses, DB load increases | Redis Cluster failover (automatic), fallback to DB |
| **Payment gateway timeout** | Checkout hangs (5K RPS) | Queue & retry, offer manual payment |
| **Search service crash** | 1/50 instances lost | Health check, immediate reroute (< 10s) |

### Durability & Data Loss Prevention
```
Booking Data (critical):
  - Synchronous replication: 2 nodes must ack
  - RPO: 0 (no data loss)
  - RTO: 30 seconds (failover)
  - Backups: daily snapshots to S3 (30-day retention)

Availability Calendar:
  - Compressed on-disk (TimescaleDB)
  - Replication: async (eventual consistency OK)
  - Backups: continuous WAL archival

Messages:
  - DynamoDB: multi-region replication
  - RPO: 1 second (eventual consistency)
  - RTO: automatic failover
```

### Availability Target
```
99.95% uptime = 22 minutes/month downtime

Per-component:
  - Search Service: 99.98% (50 instances, 1 failure tolerated)
  - Booking Service: 99.98% (50 instances)
  - Database: 99.95% (replication + failover)
  - Payment: 99.99% (third-party SLA)
  - Overall: 99.95% (achieved via redundancy)
```

---

## 9. Monitoring & Observability

### Key Metrics

| Metric | Target | Tool | Alert Threshold |
|--------|--------|------|-----------------|
| **Search Latency (P99)** | < 800ms | Prometheus | > 2000ms |
| **Booking Latency (P99)** | < 2s | New Relic | > 5s |
| **Cache Hit Ratio** | > 85% | Redis INFO | < 80% |
| **Availability Calendar Sync** | < 1min | Custom metrics | > 5min |
| **Payment Success Rate** | > 99.5% | Stripe webhooks | < 99% |
| **Booking Confirmation Rate** | > 99% | Application logs | < 98% |
| **Message Delivery Latency** | < 1s | Custom telemetry | > 5s |
| **DB Replication Lag** | < 100ms | PostgreSQL metrics | > 1s |

---

## 10. Trade-offs & Alternatives

### Decision Summary Table

| Decision | Choice | Rationale | Alternative |
|----------|--------|-----------|-------------|
| **Search DB** | Elasticsearch | Full-text, geo, facets, scales | Solr (older), PostgreSQL full-text (slow) |
| **Availability** | TimescaleDB | Time-series optimized, compression | PostgreSQL (slower), DynamoDB (expensive) |
| **Messages** | DynamoDB | Low-latency, auto-scaling, managed | Cassandra (operational overhead), Redis (durability) |
| **Reviews** | Cassandra | High write volume (100M reviews), time-series | PostgreSQL (slower), MongoDB (less scalable) |
| **Booking Consistency** | ACID transactions | Prevent overbooking, strong guarantees | Eventual consistency (risky for payments) |
| **Cache** | Redis Cluster | Sub-ms latency, clustering, simple | Memcached (no clustering), DynamoDB (cost) |

---

## 11. Summary

Airbnb's platform enables 200M daily users to search 10M property listings using Elasticsearch with geospatial queries and faceted filtering across 150K RPS, cached in Redis for 85% hit ratio. Listings metadata and user data reside in PostgreSQL with 10-node replication for strong consistency and ACID guarantees. Availability calendars optimized as TimescaleDB hypertables support efficient date-range queries with 10:1 compression and 15-minute cache TTL. Booking Service enforces atomic transactions with row-level locking to prevent overbooking, calculating taxes/fees dynamically and processing payments via PCI-compliant gateways. Cassandra stores 100M reviews with high write throughput, while DynamoDB powers real-time messaging between guests and hosts. Multi-region failover and continuous backups target 99.95% availability. Comprehensive OpenTelemetry tracing monitors search latency (< 800ms P99), booking flow (< 2s), and payment success (99.5%+).

---

## 12. References

- Airbnb Engineering Blog: https://airbnb.io/
- "Scaling Airbnb's Services" - engineering talks
- PostGIS: Spatial and Geographic Objects for PostgreSQL
- Elasticsearch Geo Queries: Official documentation
- TimescaleDB: Time-series at scale case studies
- "Designing Data-Intensive Applications" - Martin Kleppmann
- DynamoDB: Design patterns for messaging
- Cassandra: High-throughput data modeling
- Real-world Airbnb system design case studies (YouTube, blogs)
- Payment Processing: Stripe integration best practices
