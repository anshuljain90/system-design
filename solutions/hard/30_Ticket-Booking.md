# System Design: Ticket Booking System (BookMyShow / Ticketmaster)

## 1. Requirements Clarification

### Functional Requirements
1. **Browse events & shows** — Search for movies/concerts, filter by date, venue, genre
2. **View seat layout** — Display available/booked seats in real-time
3. **Reserve seats** — Lock seats temporarily (5-10 min) during booking
4. **Checkout** — Process payment with seat confirmation
5. **Booking confirmation** — Issue ticket/QR code, send to user
6. **Seat release** — Release locked seats if payment fails or timeout
7. **Cancellation** — Cancel booking, refund payment
8. **Admin features** — Create shows, set prices, modify seat layout
9. **Queue management** — Manage high-traffic spikes (surge queueing)

### Non-Functional Requirements
1. **Latency** — Seat query: < 200ms; Payment: < 2s; Booking: < 5s
2. **Scale** — 50M DAU, 500K concurrent users during peak show (Harry Potter premiere)
3. **Availability** — 99.99% for booking; 99.95% for browsing (read-heavy)
4. **Consistency** — Strong consistency for seat state (no double-booking); eventual for reviews
5. **Concurrency** — Handle 100K simultaneous seat locks; prevent race conditions
6. **Traffic spikes** — 100x traffic surge during hot releases (new movie release)

### Out of Scope
- Seat recommendations (ML-based)
- Detailed fraud detection
- Fan community features (forums, discussions)
- Third-party integrations (travel, food delivery)

---

## 2. Back-of-the-Envelope Estimation

### Traffic
- **DAU**: 50M users
- **Active bookings/day**: 50M × 0.2 bookings/day = **10M bookings/day**
- **Peak RPS**: 10M / 86400 × peak factor 10 ≈ **1,150 RPS bookings**
- **Concurrent users during peak**: 500K (e.g., major movie release)
- **Seat view queries**: 10 × 1.15K RPS ≈ **11.5K RPS**
- **Payment RPS**: 1,150 RPS (1-to-1 with bookings)
- **Concurrent seat locks**: 500K × 0.3 (30% actively locking) ≈ **150K concurrent locks**

### Storage Estimation
- **Events**: 100K events/year × 10 KB ≈ **1 GB**
- **Shows**: 100K events × 365 days × 10 KB ≈ **365 GB**
- **Seats**: 100K shows × 500 seats avg × 100 bytes (state, metadata) ≈ **5 TB**
- **Bookings**: 10M bookings/day × 365 × 5 years × 1 KB ≈ **18 TB**
- **Transactions/Payments**: 10M/day × 365 × 5 years × 500 bytes ≈ **9 TB**
- **Total**: ~35 TB active; ~100 TB with archives

### Bandwidth
- **Seat layout query**: 11.5K RPS × 50 KB ≈ **575 MB/s**
- **Booking requests**: 1,150 RPS × 5 KB ≈ **5.75 MB/s**
- **Payment processing**: 1,150 RPS × 10 KB ≈ **11.5 MB/s**
- **Total**: ~600 MB/s peak

### Cache Strategy
- **Seat layout cache**: Top 10K shows × 50 KB ≈ **500 MB** (Redis)
- **Event metadata**: Top 1K events × 10 KB ≈ **10 MB** (Redis)
- **Booking locks**: 150K active locks × 100 bytes ≈ **15 MB** (Redis Sorted Set)

---

## 3. API Design

### REST Endpoints

```
# CUSTOMER API

GET /api/v1/events/search
  Query params:
    - q (string, optional): search term
    - category (string): "movie", "concert", "sports"
    - location (string): city name
    - date_from (date): YYYY-MM-DD
    - date_to (date): YYYY-MM-DD
    - sort (string): "popularity", "release_date"
    - limit (int, default=20)

  Response 200:
  {
    "status": "success",
    "data": {
      "events": [
        {
          "id": "evt_001",
          "title": "Avatar 3",
          "category": "movie",
          "genre": ["sci-fi"],
          "poster_url": "...",
          "rating": 4.7,
          "shows": [
            {
              "show_id": "show_001",
              "venue": "PVR Cinemas NYC",
              "date": "2024-03-17",
              "show_times": ["14:00", "17:30", "20:00"],
              "available_seats": 150
            }
          ]
        }
      ]
    }
  }

GET /api/v1/shows/{show_id}/seats
  Query params:
    - time_slot (string): "14:00"

  Response 200:
  {
    "status": "success",
    "data": {
      "show_id": "show_001",
      "venue": "PVR Cinemas NYC",
      "layout": {
        "sections": [
          {
            "section_id": "A",
            "rows": [
              {
                "row_num": 1,
                "seats": [
                  {
                    "seat_id": "A_1_1",
                    "row": 1,
                    "column": 1,
                    "status": "available",  // available, booked, locked
                    "price": 12.99
                  },
                  {
                    "seat_id": "A_1_2",
                    "row": 1,
                    "column": 2,
                    "status": "locked",
                    "locked_until": "2024-03-17T10:15:00Z",
                    "price": 12.99
                  },
                  {
                    "seat_id": "A_1_3",
                    "row": 1,
                    "column": 3,
                    "status": "booked",
                    "price": 12.99
                  }
                ]
              }
            ]
          }
        ]
      },
      "pricing_rules": [
        {"section": "A", "min_price": 10, "max_price": 15},
        {"section": "B", "min_price": 8, "max_price": 12}
      ]
    }
  }

POST /api/v1/bookings/hold
  Body:
  {
    "show_id": "show_001",
    "seat_ids": ["A_1_1", "A_1_2"],
    "user_id": "usr_123",
    "hold_duration_seconds": 600  // 10 minutes
  }

  Response 201:
  {
    "status": "success",
    "data": {
      "hold_id": "hold_999",
      "seats": [
        {
          "seat_id": "A_1_1",
          "price": 12.99,
          "status": "locked"
        },
        {
          "seat_id": "A_1_2",
          "price": 12.99,
          "status": "locked"
        }
      ],
      "total_amount": 25.98,
      "expires_at": "2024-03-17T10:15:00Z"
    }
  }

POST /api/v1/bookings/confirm
  Body:
  {
    "hold_id": "hold_999",
    "payment_method_id": "pm_123",
    "user_id": "usr_123"
  }

  Response 201:
  {
    "status": "success",
    "data": {
      "booking_id": "bk_001",
      "seats": [...],
      "total_amount": 25.98,
      "payment_status": "captured",
      "confirmation_number": "ABC123XYZ789",
      "qr_code": "data:image/png;base64,...",
      "ticket_url": "https://tickets.com/bk_001"
    }
  }

DELETE /api/v1/bookings/{booking_id}
  Body: {"reason": "user_request", "email": "user@example.com"}
  Response 200:
  {
    "status": "success",
    "data": {
      "booking_id": "bk_001",
      "refund_amount": 25.98,
      "refund_status": "processing"
    }
  }

GET /api/v1/bookings/{booking_id}
  Response 200: Returns booking details, QR code, confirmation

# QUEUE API (for high-traffic events)

POST /api/v1/queue/join
  Body: {"event_id": "evt_001", "user_id": "usr_123"}
  Response 200:
  {
    "status": "success",
    "data": {
      "queue_token": "token_abc123",
      "position": 45000,
      "estimated_wait_minutes": 30
    }
  }

GET /api/v1/queue/status/{queue_token}
  Response 200:
  {
    "status": "in_queue",
    "position": 44999,
    "estimated_wait_minutes": 29
  }
```

---

## 4. Data Model / Schema Design

### Database Choice
**Primary**: PostgreSQL (ACID, transactions, advisory locks)
**Secondary**:
- **Redis**: Seat locks, hold IDs, real-time seat state cache
- **MongoDB**: Event metadata, shows, pricing rules (flexible schema)
- **Cassandra**: Booking history (immutable, append-only)

### Core Schema

```sql
-- Events Table
CREATE TABLE events (
  id BIGSERIAL PRIMARY KEY,
  external_id VARCHAR(64) UNIQUE,
  title VARCHAR(255) NOT NULL,
  description TEXT,
  category VARCHAR(50),  -- movie, concert, sports
  genre VARCHAR(255),
  rating DECIMAL(3, 2),
  poster_url VARCHAR(500),
  release_date DATE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FULLTEXT INDEX idx_title (title)
);

-- Venues Table
CREATE TABLE venues (
  id BIGSERIAL PRIMARY KEY,
  external_id VARCHAR(64) UNIQUE,
  name VARCHAR(255) NOT NULL,
  address VARCHAR(500),
  city VARCHAR(100),
  capacity INT,
  latitude DECIMAL(10, 8),
  longitude DECIMAL(11, 8),
  INDEX idx_city (city)
);

-- Shows Table
CREATE TABLE shows (
  id BIGSERIAL PRIMARY KEY,
  external_id VARCHAR(64) UNIQUE,
  event_id BIGINT NOT NULL REFERENCES events(id),
  venue_id BIGINT NOT NULL REFERENCES venues(id),
  show_date DATE NOT NULL,
  show_time TIME NOT NULL,
  screen_id VARCHAR(50),  -- for movies: screen 1, 2, etc.
  total_seats INT,
  available_seats INT,
  status VARCHAR(50),  -- upcoming, ongoing, completed, cancelled
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  UNIQUE(event_id, venue_id, show_date, show_time),
  INDEX idx_event (event_id),
  INDEX idx_venue (venue_id),
  INDEX idx_date (show_date),
  INDEX idx_status (status)
);

-- Seat Layout Table
CREATE TABLE seat_layout (
  id BIGSERIAL PRIMARY KEY,
  show_id BIGINT NOT NULL REFERENCES shows(id),
  seat_id VARCHAR(20) NOT NULL,  -- e.g., "A_1_1"
  section_id VARCHAR(10),
  row_num INT,
  column_num INT,
  seat_type VARCHAR(50),  -- standard, premium, recliner
  price DECIMAL(8, 2),
  status VARCHAR(50),  -- available, booked, locked
  locked_until TIMESTAMP,
  locked_by_hold_id VARCHAR(64),
  created_at TIMESTAMP,
  UNIQUE(show_id, seat_id),
  INDEX idx_show (show_id),
  INDEX idx_status (status),
  INDEX idx_locked_until (locked_until)
);

-- Seat Locks (Redis, but backing up to PostgreSQL periodically)
CREATE TABLE seat_locks (
  id BIGSERIAL PRIMARY KEY,
  hold_id VARCHAR(64) UNIQUE,
  show_id BIGINT NOT NULL,
  seat_id VARCHAR(20),
  user_id BIGINT,
  locked_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  expires_at TIMESTAMP,
  released_at TIMESTAMP,
  INDEX idx_show_user (show_id, user_id),
  INDEX idx_expires (expires_at)
);

-- Bookings Table
CREATE TABLE bookings (
  id BIGSERIAL PRIMARY KEY,
  external_id VARCHAR(64) UNIQUE,
  show_id BIGINT NOT NULL REFERENCES shows(id),
  user_id BIGINT NOT NULL REFERENCES users(id),
  hold_id VARCHAR(64) REFERENCES seat_locks(hold_id),
  status VARCHAR(50),  -- confirmed, completed, cancelled, refunded
  total_amount DECIMAL(10, 2),
  discount_amount DECIMAL(10, 2),
  final_amount DECIMAL(10, 2),
  payment_id VARCHAR(100),
  payment_status VARCHAR(50),  -- pending, authorized, captured, failed
  confirmation_number VARCHAR(50) UNIQUE,
  qr_code_data TEXT,
  created_at TIMESTAMP,
  confirmed_at TIMESTAMP,
  completed_at TIMESTAMP,
  cancelled_at TIMESTAMP,
  INDEX idx_user (user_id),
  INDEX idx_show (show_id),
  INDEX idx_status (status),
  INDEX idx_created_at (created_at),
  INDEX idx_confirmation (confirmation_number)
);

-- Booking Items (seats per booking)
CREATE TABLE booking_items (
  id BIGSERIAL PRIMARY KEY,
  booking_id BIGINT NOT NULL REFERENCES bookings(id),
  seat_id VARCHAR(20) NOT NULL,
  price DECIMAL(8, 2),
  seat_type VARCHAR(50),
  INDEX idx_booking (booking_id)
);

-- Seat Pricing Rules
CREATE TABLE pricing_rules (
  id BIGSERIAL PRIMARY KEY,
  show_id BIGINT NOT NULL REFERENCES shows(id),
  section_id VARCHAR(10),
  base_price DECIMAL(8, 2),
  weekend_multiplier DECIMAL(3, 2) DEFAULT 1.0,
  vip_multiplier DECIMAL(3, 2) DEFAULT 1.0,
  created_at TIMESTAMP
);

-- Queue Table (for surge capacity)
CREATE TABLE queue_entries (
  id BIGSERIAL PRIMARY KEY,
  event_id BIGINT NOT NULL REFERENCES events(id),
  user_id BIGINT NOT NULL REFERENCES users(id),
  queue_token VARCHAR(100) UNIQUE,
  position INT,
  joined_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  served_at TIMESTAMP,
  expired_at TIMESTAMP,
  INDEX idx_event (event_id),
  INDEX idx_position (event_id, position)
);
```

---

## 5. High-Level Design

### Architecture Diagram

```
┌────────────────────────────────────────────────────────────────┐
│                         Client Layer                           │
│              Web Browser / Mobile App / Desktop                │
└─────────────────────────────┬────────────────────────────────┘
                              │
                    ┌─────────┴─────────┐
                    │                   │
            ┌───────▼────────┐   ┌──────▼─────────┐
            │   CDN/WAF      │   │  Queue Service │
            │ (CloudFlare)   │   │  (Rate Limit)  │
            └───────┬────────┘   └──────┬─────────┘
                    │                   │
                    │        ┌──────────┘
                    │        │
            ┌───────▼────────▼──┐
            │  Load Balancer    │
            │   (Round-robin)   │
            └────────┬──────────┘
                     │
        ┌────────────┼────────────┬─────────────┐
        │            │            │             │
    ┌───▼──┐  ┌─────▼────┐ ┌────▼────┐  ┌────▼────┐
    │ API  │  │   API    │ │   API   │  │   API   │
    │Srv 1 │  │  Srv 2   │ │  Srv 3  │  │  Srv N  │
    └───┬──┘  └─────┬────┘ └────┬────┘  └────┬────┘
        │           │           │            │
        └───────────┼───────────┼────────────┘
                    │
        ┌───────────┼──────────┬───────────┬──────────┬─────────┐
        │           │          │           │          │         │
    ┌───▼────┐ ┌──▼────┐ ┌──▼────┐ ┌───▼───┐ ┌────▼────┐ ┌──▼──┐
    │PostgreSQL│ Redis  │MongoDB │ Cassandra│ Elasticsearch │S3  │
    │(Bookings)│(Locks) │(Events)│ (History)│(Full-text)    │QR  │
    └──────────┴────────┴────────┴─────────┴───────────────┴─────┘
         │                                         │
         │                                         │
         └─────────────┬──────────────────────────┘
                       │
            ┌──────────▼──────────┐
            │ Background Services │
            │ - Lock Release      │
            │ - Payment Capture   │
            │ - QR Code Gen       │
            │ - Notifications     │
            └─────────────────────┘
```

### Component Table

| Component | Technology | Responsibility |
|-----------|-----------|-----------------|
| **API Gateway** | Kong / AWS ALB | Rate limiting, request validation |
| **Load Balancer** | HAProxy / AWS ALB | Distribute traffic |
| **API Server** | Go / Python (FastAPI) | REST endpoints, business logic |
| **PostgreSQL** | PostgreSQL 14+ | Bookings, seat state, transactions |
| **Redis** | Redis Cluster | Seat locks, hold IDs, real-time cache |
| **MongoDB** | MongoDB 5.0 | Events, shows, venues, pricing |
| **Cassandra** | Cassandra 4.0 | Booking history, audit log |
| **Elasticsearch** | Elasticsearch 8.x | Full-text search on events |
| **Kafka** | Apache Kafka 3.x | Async events (bookings, cancellations) |
| **Payment Service** | Stripe / PayPal | Payment processing |
| **Queue Manager** | Redis + Go service | Queue management during surge |
| **S3/CloudFront** | AWS S3 + CloudFront | QR codes, posters |

### Core Workflow — Seat Booking

```mermaid
sequenceDiagram
    participant User as User
    participant API as API Server
    participant Redis as Redis (Locks)
    participant PG as PostgreSQL
    participant PaymentSvc as Payment Service
    participant QRSvc as QR Code Service

    User->>API: Browse events & shows
    API->>MongoDB: Query events
    MongoDB-->>API: Return events
    API-->>User: Display events

    User->>API: Select show, view seats
    API->>Redis: Get seat layout (cache)
    alt Cache Hit
        Redis-->>API: Seat layout (50ms)
    else Cache Miss
        API->>PG: Query seat_layout table
        PG-->>API: Seat layout (200ms)
        API->>Redis: Cache result (5 min TTL)
    end
    API-->>User: Display seat layout

    User->>API: Select seats A_1_1, A_1_2
    API->>Redis: GETSET for each seat<br/>(atomic lock)
    alt Lock Acquired
        Redis-->>API: Lock granted
        API->>Redis: Add to set: hold_999<br/>ZADD holds:show_001<br/>seats=[A_1_1, A_1_2]
        Redis-->>API: Hold created
        API->>PG: Record hold<br/>UPDATE seat_layout<br/>SET status=locked<br/>WHERE seat_id=A_1_1
        PG-->>API: Recorded
        API-->>User: Seats locked for 10min<br/>(expires_at: T+10m)
    else Lock Failed
        Redis-->>API: Lock conflict
        API-->>User: Seat unavailable<br/>(someone locked it)
    end

    User->>API: Complete payment
    API->>PaymentSvc: Authorize payment ($25.98)
    PaymentSvc-->>API: Authorization successful
    API->>API: Verify hold still valid
    API->>Redis: Check hold_999 exists<br/>EXPIRE not reached
    Redis-->>API: Hold valid
    API->>PG: Create booking<br/>INSERT INTO bookings<br/>INSERT INTO booking_items
    PG-->>API: Booking created (bk_001)
    API->>PaymentSvc: Capture payment
    PaymentSvc-->>API: Payment captured
    API->>PG: Update seat_layout<br/>SET status=booked<br/>WHERE seat_id IN (A_1_1, A_1_2)
    PG-->>API: Seats marked booked
    API->>Redis: Delete hold<br/>DEL holds:show_001:hold_999
    Redis-->>API: Hold deleted
    API->>QRSvc: Generate QR code
    QRSvc-->>API: QR code PNG
    API->>S3: Upload QR code
    S3-->>API: S3 URL
    API->>PG: Store QR code URL
    API-->>User: Booking confirmed<br/>confirmation_number: ABC123XYZ789<br/>QR code, ticket URL
```

### Step-by-Step Workflow

**Phase 1: Browse & Select Seats (< 500ms)**
1. User searches for events (Elasticsearch full-text)
2. Browse shows for selected event (MongoDB query)
3. Select show → View seat layout:
   - Check Redis cache first (5-min TTL)
   - If miss: Query PostgreSQL `seat_layout` table
   - Return seat status (available, booked, locked)
   - Include pricing rules

**Phase 2: Lock Seats (< 200ms, atomic)**
1. User selects seats (e.g., A_1_1, A_1_2)
2. **Atomic lock operation** (Redis):
   - Use Lua script to atomically:
     - Check all seats status = "available"
     - Set all seats to "locked" with hold_id
     - Add to holds set with expiration (10 minutes)
   - If any seat unavailable: ABORT (transaction fails)
3. If successful:
   - Record hold in PostgreSQL (for recovery)
   - Return hold_id to client
4. If failed:
   - Return error "Seat no longer available"

**Phase 3: Payment & Confirmation (< 5s)**
1. User submits payment info
2. **Authorize payment**:
   - Call Stripe/PayPal API
   - Reserve funds (authorization)
   - Must succeed before booking confirmed
3. **Verify hold still valid**:
   - Check Redis: hold still exists + not expired
   - If expired: Release seats, error to user
4. **Create booking**:
   - Transaction in PostgreSQL:
     - INSERT booking record
     - INSERT booking_items (per seat)
     - UPDATE seats: status = "booked"
     - UPDATE shows: available_seats -= 2
   - All-or-nothing: if any fails, rollback
5. **Capture payment**:
   - Call Stripe to finalize charge
   - If fails: Mark booking as "payment_failed"
6. **Clean up hold**:
   - Delete from Redis
   - Update PostgreSQL hold record
7. **Generate confirmation**:
   - Create confirmation number (random)
   - Generate QR code (booking_id + seat_ids)
   - Upload to S3
   - Store URL in booking record
8. **Return success**:
   - Confirmation number
   - QR code
   - Ticket URL (email + mobile)

**Phase 4: Release Expired Locks**
- Background job every 30s:
  - Query Redis: all expires_at < now()
  - For each expired hold:
    - Release locks: SET seat status = "available"
    - Update PostgreSQL
    - Publish notification (if email wanted)

---

## 6. Deep Dive

### Component 1: Seat Locking with Race Condition Prevention

**Challenge**: 150K concurrent lock requests during peak (major movie premiere). Traditional row-level locks cause timeouts. Must prevent double-booking without sacrificing performance.

**Solution**: Redis-based pessimistic locking with Lua atomicity

**Architecture**:
```
Single-point-of-truth: Redis (in-memory, atomic operations)
Backup: PostgreSQL (for recovery, audit)
Conflict resolution: Lua scripts (atomic multi-step operations)
```

**Implementation**:
```lua
-- Redis Lua Script: Atomic seat lock
-- KEYS[1] = show_id
-- ARGV[1] = hold_id
-- ARGV[2] = seat_ids (JSON: ["A_1_1", "A_1_2"])
-- ARGV[3] = expires_at (unix timestamp)

local show_id = KEYS[1]
local hold_id = ARGV[1]
local seat_ids = cjson.decode(ARGV[2])
local expires_at = tonumber(ARGV[3])

-- Step 1: Check all seats are available
for _, seat_id in ipairs(seat_ids) do
    local key = "show:" .. show_id .. ":seat:" .. seat_id
    local status = redis.call('HGET', key, 'status')
    if status ~= 'available' then
        return {err = "Seat " .. seat_id .. " is " .. status}
    end
end

-- Step 2: Lock all seats atomically
for _, seat_id in ipairs(seat_ids) do
    local key = "show:" .. show_id .. ":seat:" .. seat_id
    redis.call('HSET', key, 'status', 'locked')
    redis.call('HSET', key, 'hold_id', hold_id)
    redis.call('HSET', key, 'locked_at', redis.call('TIME')[1])
    redis.call('EXPIRE', key, expires_at - redis.call('TIME')[1])
end

-- Step 3: Add to holds set for tracking
redis.call('ZADD', 'shows:' .. show_id .. ':holds', expires_at, hold_id)
redis.call('HSET', 'hold:' .. hold_id, 'seats', cjson.encode(seat_ids))
redis.call('EXPIRE', 'hold:' .. hold_id, expires_at - redis.call('TIME')[1])

return {ok = 'Locked'}
```

**Go Implementation**:
```go
type SeatLockService struct {
    redis *redis.Client
    db *sql.DB
    lockScript *redis.Script  // Lua script compiled
}

func (s *SeatLockService) LockSeats(ctx context.Context,
    showID string, seatIDs []string, holdID string, durationSec int) error {

    expiresAt := time.Now().Add(time.Duration(durationSec) * time.Second).Unix()

    // Execute Lua script (atomic)
    result, err := s.lockScript.Run(ctx, s.redis,
        []string{showID},
        []interface{}{holdID, json.Marshal(seatIDs), expiresAt},
    ).Result()

    if err != nil {
        return fmt.Errorf("lock failed: %w", err)
    }

    // Lua returned error
    if result.(map[string]interface{})["err"] != nil {
        return fmt.Errorf("seat unavailable")
    }

    // Persist to PostgreSQL (async, for recovery)
    go s.persistLock(ctx, showID, seatIDs, holdID, expiresAt)

    return nil
}

// Release lock (on timeout or cancellation)
func (s *SeatLockService) ReleaseLock(ctx context.Context,
    showID, holdID string, seatIDs []string) error {

    // Delete from Redis
    for _, seatID := range seatIDs {
        key := fmt.Sprintf("show:%s:seat:%s", showID, seatID)
        s.redis.HSet(ctx, key, "status", "available")
        s.redis.HDel(ctx, key, "hold_id", "locked_at")
    }
    s.redis.Del(ctx, fmt.Sprintf("hold:%s", holdID))

    // Update PostgreSQL
    _, err := s.db.ExecContext(ctx, `
        UPDATE seat_layout
        SET status = 'available', locked_until = NULL
        WHERE show_id = $1 AND seat_id = ANY($2)
    `, showID, pq.Array(seatIDs))

    return err
}
```

**Performance**:
- Lock request: 5-10ms (Redis Lua script execution)
- Release on timeout: 20-50ms (batch operation)
- Lock success rate: 99%+ (no timeouts under normal load)

**Conflict Resolution**:
- **Both clients try to lock same seat**: Redis script returns error; client retries different seat
- **Client timeout during payment**: Background job releases lock after 10 minutes
- **Duplicate payment request (idempotency)**: Check booking exists; if so, return existing booking

**Trade-offs**:

| Approach | Latency | Safety | Complexity |
|----------|---------|--------|-----------|
| **Redis Lua locks** | 5-10ms | Atomic | Low |
| **PostgreSQL row locks** | 50-100ms | ACID | Medium |
| **Pessimistic + queue** | 20-30ms | Safe | High |
| **Optimistic locking** | 2-5ms | Non-atomic (retry) | Medium |

**Recommendation**: Redis Lua script for fast atomic locks + PostgreSQL for audit/recovery.

### Component 2: High-Traffic Queue Management (Surge Capacity)

**Challenge**: 500K concurrent users during new movie premiere (100x normal traffic). Bookings API throttles at 1,150 RPS; actual demand: 10K+ RPS. Must gracefully degrade and queue users fairly.

**Solution**: Virtual queue system with token-based access

**Architecture**:
```
Normal traffic (< 1,150 RPS): Direct booking
Surge traffic (> 1,150 RPS): Route to queue
Queue manager: Issue tokens to users → Access booking API
Rate limiting: Tokens issued at 1,150 per second
```

**Implementation**:
```go
type QueueManager struct {
    redis *redis.Client
    db *sql.DB
    maxRPS int  // 1,150 RPS (booking API capacity)
}

// On receipt of booking request
func (q *QueueManager) RouteRequest(ctx context.Context,
    eventID string, userID int64) (*BookingResponse, error) {

    // Check current load
    currentRPS := q.getCurrentRPS()  // From metrics
    if currentRPS < q.maxRPS * 0.8 {
        // Under capacity: direct booking
        return q.bookDirect(ctx)
    }

    // Over capacity: put in queue
    position := q.AddToQueue(ctx, eventID, userID)
    return nil, NewQueuedError(position, eventID)
}

// Add user to queue
func (q *QueueManager) AddToQueue(ctx context.Context,
    eventID string, userID int64) int64 {

    queueToken := generateUUID()
    currentTime := time.Now().Unix()

    // Add to Redis sorted set (ordered by join time)
    position := q.redis.ZIncrBy(ctx,
        fmt.Sprintf("queue:%s", eventID),
        1,
        fmt.Sprintf("user:%d", userID),
    ).Val()

    // Store token mapping
    q.redis.Set(ctx,
        fmt.Sprintf("queue_token:%s", queueToken),
        fmt.Sprintf("%s:%d", eventID, userID),
        24*time.Hour,
    )

    // Persist to DB
    q.db.ExecContext(ctx, `
        INSERT INTO queue_entries
        (event_id, user_id, queue_token, position, joined_at)
        VALUES ($1, $2, $3, $4, $5)
    `, eventID, userID, queueToken, int(position), currentTime)

    return int64(position)
}

// Token issuer: Run continuously, issue tokens at maxRPS rate
func (q *QueueManager) IssueTokens(ctx context.Context) {
    ticker := time.NewTicker(time.Second / time.Duration(q.maxRPS))
    defer ticker.Stop()

    for {
        select {
        case <-ticker.C:
            // Get next user in all active queues
            eventIDs := q.getActiveEvents()
            for _, eventID := range eventIDs {
                user := q.redis.ZRange(ctx,
                    fmt.Sprintf("queue:%s", eventID),
                    0, 0,  // First user
                ).Val()

                if len(user) > 0 {
                    // Issue token
                    q.redis.Set(ctx,
                        fmt.Sprintf("access_token:%s", user[0]),
                        "1",
                        30*time.Second,  // Token valid for 30s
                    )
                    // Remove from queue
                    q.redis.ZRem(ctx, fmt.Sprintf("queue:%s", eventID), user[0])
                }
            }
        case <-ctx.Done():
            return
        }
    }
}

// Client polls for token
func (q *QueueManager) PollForToken(ctx context.Context,
    queueToken string) (bool, error) {

    userKey := q.redis.Get(ctx, fmt.Sprintf("queue_token:%s", queueToken)).Val()
    hasToken := q.redis.Exists(ctx, fmt.Sprintf("access_token:%s", userKey)).Val() > 0

    if hasToken {
        // Token issued, user can proceed to booking
        return true, nil
    }

    // Still waiting in queue
    position := q.redis.ZRank(ctx,
        fmt.Sprintf("queue:%s", userKey),
        userKey,
    ).Val()

    return false, fmt.Errorf("position %d, wait ~%d min", position, position/(1150/60))
}

// Client attempts booking with token
func (q *QueueManager) BookWithToken(ctx context.Context,
    token string, booking *BookingRequest) error {

    // Verify token is valid
    if !q.redis.Exists(ctx, fmt.Sprintf("access_token:...", token)).Val() {
        return errors.New("token expired or invalid")
    }

    // Proceed with booking
    return q.bookDirect(ctx, booking)
}
```

**Performance**:
- Queue join: 5-10ms (Redis ZADD)
- Token issuance: Rate-limited to 1,150/sec (throughput limit)
- Token poll: 5-10ms (Redis GET)
- Wait time: On average 10K requests / 1,150 RPS = ~8.7 seconds

**User Experience**:
```
Normal load:
  User: POST /bookings → 500ms → Confirmation

Surge load:
  User: POST /bookings → Queue response (position 45000)
  User: GET /queue/status → Still waiting
  (After 8-30s) → Token issued
  User: POST /bookings (with token) → 500ms → Confirmation
```

**Surge Capacity Upgrades**:
- Pre-event: Scale booking API to 2,000+ RPS (add instances)
- Issue tokens at higher rate during peak (2,000/sec)
- Reduce queue by 50%+
- Cost: Extra servers for 1-2 hours

**Trade-offs**:

| Approach | User Experience | Capacity | Complexity |
|----------|-----------------|----------|-----------|
| **Virtual queue** | Transparent, fair | Predictable | Medium |
| **Drop requests** | Angry users | Higher (no queue) | Low |
| **Booking timeout** | Frustrating | Lower (retry loops) | Low |
| **Dynamic pricing surge** | Expensive tickets | Higher (fewer takers) | High |

**Recommendation**: Virtual queue for fairness; pre-scale booking API for major events.

### Component 3: Payment Idempotency & Refund Handling

**Challenge**: At 1,150 RPS payment processing, network timeouts, duplicate requests, and concurrent refunds create risk of double-charging or incomplete refunds.

**Solution**: Idempotent payment API with 3-phase transaction model

**Architecture**:
```
Authorize (Reserve)
    ↓
Booking Confirmed
    ↓
Capture (Charge)
    ↓
Delivery/Completion
    ↓
Refund (if cancelled)
```

**Implementation**:
```go
const IdempotencyKeyTTL = 24 * time.Hour

type PaymentService struct {
    stripe *stripe.Client
    db *sql.DB
    cache *redis.Client
}

// Phase 1: Authorize payment (reserve funds)
func (p *PaymentService) AuthorizePayment(ctx context.Context,
    bookingID string, amount float64, idempotencyKey string) (string, error) {

    // Check if already processed
    cacheKey := fmt.Sprintf("payment:authorize:%s", idempotencyKey)
    if cached := p.cache.Get(ctx, cacheKey).Val(); cached != "" {
        return cached, nil  // Return cached transaction ID
    }

    // Call Stripe with idempotency key
    intent, err := p.stripe.PaymentIntents.New(&stripe.PaymentIntentParams{
        Amount:           stripe.Int64(int64(amount * 100)),  // cents
        Currency:         stripe.String("usd"),
        ConfirmationMethod: stripe.String("manual"),
        Confirm:          stripe.Bool(true),
        IdempotencyKey:   stripe.String(idempotencyKey),
    })
    if err != nil {
        return "", err
    }

    // Save to DB
    p.db.ExecContext(ctx, `
        INSERT INTO payments
        (booking_id, transaction_id, amount, status)
        VALUES ($1, $2, $3, 'authorized')
    `, bookingID, intent.ID, amount)

    // Cache (Stripe guarantees idempotency for 24h)
    p.cache.Set(ctx, cacheKey, intent.ID, IdempotencyKeyTTL)

    return intent.ID, nil
}

// Phase 2: Capture payment (charge funds)
func (p *PaymentService) CapturePayment(ctx context.Context,
    bookingID string) error {

    // Get transaction ID from DB
    var transactionID string
    p.db.QueryRowContext(ctx, `
        SELECT transaction_id FROM payments WHERE booking_id = $1
    `, bookingID).Scan(&transactionID)

    // Idempotency: Check if already captured
    if status := p.getPaymentStatus(transactionID); status == "captured" {
        return nil  // Already captured
    }

    // Capture funds (Stripe idempotent)
    _, err := p.stripe.PaymentIntents.Confirm(transactionID,
        &stripe.PaymentIntentParams{})
    if err != nil {
        return err
    }

    // Update DB
    p.db.ExecContext(ctx, `
        UPDATE payments SET status = 'captured' WHERE booking_id = $1
    `, bookingID)

    return nil
}

// Phase 3: Refund (if booking cancelled)
func (p *PaymentService) RefundPayment(ctx context.Context,
    bookingID string, idempotencyKey string) error {

    // Check if already refunded
    cacheKey := fmt.Sprintf("payment:refund:%s", idempotencyKey)
    if cached := p.cache.Get(ctx, cacheKey).Val(); cached != "" {
        return nil  // Already refunded
    }

    // Get transaction from DB
    var transactionID string
    var amount float64
    p.db.QueryRowContext(ctx, `
        SELECT transaction_id, amount FROM payments WHERE booking_id = $1
    `, bookingID).Scan(&transactionID, &amount)

    // Check if already refunded
    charge := p.stripe.Charges.Get(transactionID, nil)
    if charge.Refunded {
        return nil
    }

    // Issue refund (Stripe idempotent)
    _, err := p.stripe.Refunds.New(&stripe.RefundParams{
        Charge:         stripe.String(transactionID),
        IdempotencyKey: stripe.String(idempotencyKey),
    })
    if err != nil {
        return err
    }

    // Update DB
    p.db.ExecContext(ctx, `
        UPDATE payments SET status = 'refunded' WHERE booking_id = $1
    `, bookingID)

    // Cache refund
    p.cache.Set(ctx, cacheKey, "true", IdempotencyKeyTTL)

    return nil
}

// Idempotency key generation (client-side)
func GenerateIdempotencyKey(bookingID string, action string) string {
    return fmt.Sprintf("%s:%s:%d", bookingID, action, time.Now().Unix())
}
```

**Idempotency Guarantees**:
- **Client**: Generates unique idempotency key per request
- **Server**: Stripe API handles idempotency (24h window)
- **Cache**: 24h TTL ensures retries return same response
- **Database**: Single source of truth for payment state

**Refund Flow**:
```
User cancels booking:
  1. Check booking status (must be "confirmed", not "completed")
  2. If valid, mark booking as "refund_requested"
  3. Call RefundPayment with idempotency key
  4. Stripe processes refund (2-3 business days)
  5. Update booking status to "refunded"
  6. Send notification to user
```

**Error Handling**:

| Error | Cause | Handling |
|-------|-------|----------|
| **Timeout** | Network timeout during auth | Retry with same idempotency key → Same response |
| **Declined** | Card insufficient funds | Return error, prompt new payment method |
| **Duplicate** | Client retries request | Return cached response (idempotent) |
| **Already refunded** | Multiple refund requests | Check status, return success (idempotent) |
| **Stripe API down** | Stripe unavailable | Queue payment for retry, return error to user |

**Trade-offs**:

| Approach | Consistency | Latency | Complexity |
|----------|-------------|---------|-----------|
| **Authorize only** | Weak (funds reserved) | 200ms | Low |
| **Authorize + Capture** | Strong | 400ms | Medium |
| **Async capture** | Eventual | 100ms | High |
| **Pre-auth with capture** | Strong + fast | 300ms | High |

**Recommendation**: Authorize + Capture with idempotency keys for strong consistency and reliability.

---

## 7. Scalability & Performance

### Scaling Per Layer

**API Server Layer**:
- Stateless Go servers: 100-150 RPS per instance
- At 1,150 RPS peak: 8-12 instances + 3 extra for queue management
- Auto-scaling: CPU > 70% → add instance
- Queue servers: Separate microservice, 1-2 instances

**Database Layer**:
- **PostgreSQL** (Bookings, Payments):
  - Primary + 3 read replicas
  - Sharding by show_id (100 shards)
  - Connection pool: 5K connections per shard
  - Query latency: < 50ms (P99)

- **MongoDB** (Events, Shows):
  - Replica set: 3 nodes
  - Index on {event_id, show_date}
  - Auto-sharding by event_id
  - Query latency: < 20ms (P99)

- **Redis** (Locks, Cache):
  - Redis Cluster: 10 nodes
  - Max throughput: 100K ops/sec
  - Eviction: LRU when memory full

### Indexing Strategy

**PostgreSQL Indexes**:
```sql
CREATE INDEX idx_booking_user ON bookings(user_id, created_at DESC);
CREATE INDEX idx_seat_show ON seat_layout(show_id, status);
CREATE INDEX idx_payment_status ON payments(status);
CREATE INDEX idx_hold_expires ON seat_locks(expires_at);
```

**Redis Keys**:
- `show:{show_id}:seat:{seat_id}` → HASH (status, hold_id, price)
- `show:{show_id}:holds` → ZSET (scores = expire_time, members = hold_id)
- `hold:{hold_id}` → HASH (seats, user_id, created_at)
- `queue:{event_id}` → ZSET (scores = join_time, members = user_id)

### Optimization Techniques

**Batch Operations**:
- Lock multiple seats in single Lua script (5 seats = same latency as 1)
- Query multiple bookings in single PostgreSQL transaction

**Caching**:
- Seat layout: 5-minute TTL (Redis)
- Event metadata: 24-hour TTL (Redis)
- Popular shows: Aggressive caching (1-hour TTL)

**Connection Pooling**:
- PgBouncer: 5K connections, 50 reserved for writers
- MongoDB: 1K connections, auto-scaling

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios

| Component | Failure | Impact | Mitigation |
|-----------|---------|--------|-----------|
| **Redis down** | Locks fail, locks released | Queue seats, fallback to PostgreSQL locks (slow) | Auto-failover to replica |
| **PostgreSQL down** | Bookings unavailable | Circuit breaker: return error | Sync to read replica within 1s |
| **Payment service down** | Can't charge | Queue bookings, manual capture later | Retry with exponential backoff |
| **Lock timeout** | Seat lock expires, released | User sees "seat unavailable" | Automatic re-lock, user retries |
| **API server crash** | Some requests fail | Load balancer routes to healthy servers | Auto-restart on failure |
| **Network partition** | Some DBs unreachable | Use quorum consensus | Multi-region failover |

### Consistency Model

**Strong Consistency**:
- Seat state (available/booked/locked)
- Booking confirmation (immediately visible)
- Payment status

**Eventual Consistency**:
- Show available seats count (updated async)
- Reviews/ratings (updated hourly)

### Recovery Procedures

**Lock Expiration Recovery**:
- Background job every 30s
- Query Redis: `ZRANGE shows:{show_id}:holds 0 -1 BYSCORE -inf now`
- Release expired locks
- Update PostgreSQL

**Payment Recovery**:
- Daily reconciliation job
- Compare Stripe transactions vs. PostgreSQL records
- Fix discrepancies (e.g., authorized but not captured)

**Booking Consistency**:
- Hourly: Verify sum(booked_seats) ≤ show.total_seats
- Alert if inconsistency found
- Manual intervention to resolve

---

## 9. Monitoring & Observability

### Key Metrics

| Metric | Target | Alert Threshold | Tool |
|--------|--------|-----------------|------|
| **Booking latency (P99)** | < 500ms | > 1s | CloudWatch |
| **Seat lock latency (P99)** | < 50ms | > 100ms | CloudWatch |
| **Lock success rate** | 99% | < 95% | Custom |
| **Payment success rate** | > 99.5% | < 99% | Stripe webhooks |
| **Queue wait time (P50)** | < 5min | > 10min | Custom |
| **API error rate** | < 0.1% | > 0.5% | CloudWatch |
| **Redis memory usage** | < 80% | > 90% | CloudWatch |
| **PostgreSQL query latency (P99)** | < 50ms | > 100ms | DataDog |
| **Lock release delay** | < 1min | > 5min | Custom |

### Alerting (PagerDuty)

- Booking latency P99 > 1s → Page on-call
- Payment success rate < 99% → Page on-call
- Lock success rate < 95% → Page on-call
- Redis memory > 90% → Alert ops team (scale cache)
- Queue wait time > 30min → Alert ops (investigate surge)

---

## 10. Trade-offs & Alternatives

| Decision | Choice | Rationale | Alternative |
|----------|--------|-----------|-------------|
| **Lock storage** | Redis + PostgreSQL | Speed + durability | PostgreSQL only (slow), Redis only (data loss risk) |
| **Queue type** | Virtual queue (token-based) | Fair, transparent | Drop requests (angry users), FCFS (unfair) |
| **Payment model** | Authorize + Capture | Safe, PCI-compliant | Charge immediately (refund risk), Async capture (complex) |
| **Seat state** | Redis + cache | Fast reads, consistent | PostgreSQL only (slow), Cache only (staleness) |
| **Event metadata** | MongoDB | Flexible, denormalized | PostgreSQL (normalized, slower) |
| **Lock TTL** | 10 minutes | Balances UX vs. fairness | 5min (too short), 15min (users hog seats) |

---

## 11. Summary

This ticket booking system handles 500K concurrent users during peak loads through Redis-based pessimistic locking for atomic seat reservations (5-10ms latency), virtual queue management to gracefully degrade under surge, and PostgreSQL sharding for strong ACID guarantees on bookings and payments. The architecture separates concerns: Redis for sub-millisecond seat state, PostgreSQL for transactional bookings, MongoDB for flexible event/show metadata, and Cassandra for immutable booking history. Reliability is achieved through idempotent payment processing with 24-hour caching, automatic lock expiration, and multi-phase transactions (authorize-confirm-capture) preventing double-charging and ensuring refund integrity.

---

## 12. References

- **High-Traffic Ticketing**: Ticketmaster's architecture patterns — https://www.ticketmaster.com/
- **Redis Lua Scripting**: https://redis.io/commands/eval/
- **PostgreSQL Advisory Locks**: https://www.postgresql.org/docs/current/explicit-locking.html
- **Stripe Payment API**: https://stripe.com/docs/api
- **Virtual Queue Design**: AWS re:Invent talks on capacity management
- **DDIA Book**: Chapters 2-4 (Consistency, Transactions, Data Structures)
- **Designing Data-Intensive Applications**: Chapter 7 (Consensus)
