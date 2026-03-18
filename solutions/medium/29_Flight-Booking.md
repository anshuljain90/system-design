# Flight Booking System Design

## 1. Requirements Clarification

### Functional Requirements
- Search flights by origin, destination, date, passenger count
- Filter by price, duration, airline, stops, departure time
- Display real-time seat availability
- Booking with seat selection and passenger details
- Payment processing for flight tickets
- Booking modification (date change, seat upgrade)
- Cancellation with refund policy
- Integration with multiple airline inventory systems
- Multi-leg/round-trip support
- Group bookings (up to 9 passengers)
- Itinerary management and ticket download

### Non-Functional Requirements
- Search response time: <300ms
- 50M monthly searches, 5M monthly bookings
- 100K searches per second (peak)
- 10K bookings per second (peak)
- 99.99% uptime SLA
- Real-time inventory synchronization (seconds)
- No overbooking allowed
- Strict compliance with airline/payment regulations
- Support 10 currencies with live exchange rates

### Out of Scope
- Airline crew scheduling
- Aircraft maintenance planning
- Baggage tracking (post-booking)
- In-flight services platform
- Ancillary services (seat selection handled)
- Seat map visualization (basic display only)

---

## 2. Back-of-the-Envelope Estimation

### Scale Calculations
```
Searches: 50M/month = 1.67M/day = 19.3K RPS average, 100K RPS peak
Bookings: 5M/month = 166K/day = 1.93K RPS average, 10K RPS peak
Conversion rate: 10%
Repeat searches: 3x (search → refine → final)
Total search RPS: 100K peak

Flight segments: 10,000 routes × 30 flights/day = 300K flights/day
Seats per flight: 350 average
Total seats: 105M seats/day available

Concurrent users: 200K peak (search), 20K peak (booking)
```

### Storage Estimation
```
Flight metadata (yearly):
- 300K flights/day × 365 = 109.5M flight records
- Per flight: 2KB (departure, arrival, times, aircraft, pricing) = 219GB

Seat inventory (current + 1 year lookhead):
- 105M seats/day × 365 = 38B seats
- Per seat state: 8 bytes (seat_id + status) = 304GB

Bookings (2-year retention):
- 5M bookings/month × 24 months = 120M bookings
- Per booking: 5KB (passengers, itinerary, payment) = 600GB

Search index (cached):
- Top 1000 routes indexed = 1TB

Total: ~2.5TB (excluding archives)
```

### Bandwidth Estimation
```
Search responses: 100K RPS × 5KB = 500 MB/s (4 Gbps)
Booking transactions: 10K RPS × 20KB = 200 MB/s (1.6 Gbps)
Seat availability updates: 300K flights × 100 bytes = 30 MB/s
Total: ~6-8 Gbps ingress, 10-12 Gbps egress
```

### Cache Estimation
```
Popular routes (Pareto): 20% routes = 80% searches
Popular routes: 2000 × 365 = 730K daily flight data
Cache: 730K × 10KB = 7.3GB

Seat inventory cache (next 7 days):
- 7 × 105M = 735M seats
- 735M × 1 byte = 735MB

User sessions: 200K concurrent × 5KB = 1GB

Total Redis cache: 10GB (modest relative to storage)
```

---

## 3. API Design

### Search Flights
```
GET /api/v1/flights/search
Query Parameters:
  - origin: string (airport code, e.g., JFK)
  - destination: string (airport code, e.g., LAX)
  - departDate: date (YYYY-MM-DD)
  - returnDate: date (optional, for round-trip)
  - passengers: integer (1-9)
  - cabinClass: enum (economy, business, first)
  - priceMin, priceMax: integer (USD)
  - maxStops: integer (0, 1, 2)
  - airline: string (optional, filter)
  - departTimeFrom, departTimeTo: time (optional)
  - limit: integer (default 20)
  - sortBy: enum (price, duration, departure, airline)

Response 200:
{
  "searchId": "search_abc123",
  "origin": "JFK",
  "destination": "LAX",
  "departDate": "2026-04-15",
  "returnDate": "2026-04-22",
  "passengers": 2,
  "totalResults": 5432,
  "flights": [
    {
      "flightId": "flight_123",
      "itineraryId": "itinerary_456",
      "outbound": {
        "flightNumber": "AA1234",
        "departure": "2026-04-15T08:00:00Z",
        "arrival": "2026-04-15T11:30:00Z",
        "departureAirport": "JFK",
        "arrivalAirport": "LAX",
        "airline": "American Airlines",
        "aircraft": "Boeing 787-9",
        "duration": 330,
        "stops": 0,
        "cabins": {
          "economy": {
            "price": 250,
            "seatsAvailable": 45,
            "baggage": "1 carry-on, 1 checked"
          },
          "business": {
            "price": 800,
            "seatsAvailable": 12,
            "baggage": "2 carry-on, 2 checked"
          }
        }
      },
      "return": {
        "flightNumber": "AA5678",
        "departure": "2026-04-22T14:00:00Z",
        "arrival": "2026-04-22T17:30:00Z",
        "duration": 330,
        "stops": 0,
        "cabins": {
          "economy": {
            "price": 230,
            "seatsAvailable": 60
          }
        }
      },
      "totalPrice": 960,
      "tax": 96,
      "grandTotal": 1056,
      "validUntil": "2026-03-17T14:30:00Z"
    }
  ],
  "filters": {
    "airlines": ["AA", "UA", "DL"],
    "priceRange": {"min": 200, "max": 2000},
    "departureHours": ["early", "morning", "afternoon"]
  }
}
```

### Get Flight Details
```
GET /api/v1/flights/{flightId}

Response 200:
{
  "flightId": "flight_123",
  "flightNumber": "AA1234",
  "airline": "American Airlines",
  "aircraft": {
    "model": "Boeing 787-9",
    "seatsPerRow": 10,
    "cabins": [
      {
        "name": "economy",
        "rows": 35,
        "layout": "3-3-3"
      }
    ]
  },
  "departure": {
    "airport": "JFK",
    "city": "New York",
    "time": "2026-04-15T08:00:00Z",
    "gate": "B15",
    "terminal": "4"
  },
  "arrival": {
    "airport": "LAX",
    "city": "Los Angeles",
    "time": "2026-04-15T11:30:00Z",
    "gate": "TBD",
    "terminal": "1"
  },
  "duration": 330,
  "distance": 2500,
  "stops": 0,
  "meals": "Lunch service",
  "seatMap": {
    "cabin": "economy",
    "seats": [
      {"seatId": "1A", "status": "available", "price": 250},
      {"seatId": "1B", "status": "available", "price": 250},
      {"seatId": "1C", "status": "occupied"},
      {"seatId": "1D", "status": "blocked"}
    ]
  }
}
```

### Create Booking
```
POST /api/v1/bookings

Request:
{
  "itineraryId": "itinerary_456",
  "outboundFlightId": "flight_123",
  "returnFlightId": "flight_124",
  "passengers": [
    {
      "title": "Mr",
      "firstName": "John",
      "lastName": "Doe",
      "dateOfBirth": "1990-05-15",
      "email": "john@example.com",
      "phone": "+1234567890",
      "passport": "AB123456",
      "nationality": "US",
      "selectedSeats": {
        "outbound": "12A",
        "return": "12A"
      }
    },
    {
      "title": "Mrs",
      "firstName": "Jane",
      "lastName": "Doe",
      "dateOfBirth": "1992-07-20",
      "selectedSeats": {
        "outbound": "12B",
        "return": "12B"
      }
    }
  ],
  "cabinClass": "economy",
  "paymentMethodId": "pm_xyz",
  "contactEmail": "john@example.com",
  "priceQuoteId": "quote_789"
}

Response 201:
{
  "bookingId": "booking_001",
  "confirmationCode": "ABC123XYZ",
  "status": "confirmed",
  "passengers": [
    {
      "passengerId": "pax_123",
      "name": "John Doe",
      "ticketNumber": "0011234567890",
      "seat": "12A"
    }
  ],
  "itinerary": {
    "outbound": {
      "flightNumber": "AA1234",
      "departure": "2026-04-15T08:00:00Z",
      "arrival": "2026-04-15T11:30:00Z"
    },
    "return": {
      "flightNumber": "AA5678",
      "departure": "2026-04-22T14:00:00Z",
      "arrival": "2026-04-22T17:30:00Z"
    }
  },
  "totalPrice": 1056,
  "paymentId": "pay_456",
  "paymentStatus": "completed",
  "issueTime": "2026-03-17T10:00:00Z",
  "expiryTime": "2026-04-15T08:00:00Z"
}
```

### Check Seat Availability
```
GET /api/v1/flights/{flightId}/seats?cabin=economy

Response 200:
{
  "flightId": "flight_123",
  "cabin": "economy",
  "availableSeats": [
    {
      "seatId": "1A",
      "price": 250,
      "location": "window"
    },
    {
      "seatId": "1B",
      "price": 230,
      "location": "middle"
    },
    {
      "seatId": "1C",
      "price": 250,
      "location": "window"
    }
  ],
  "totalAvailable": 145,
  "totalSeats": 250,
  "reservationToken": "res_token_abc",
  "expiresAt": "2026-03-17T14:15:00Z"
}
```

### Modify Booking
```
PUT /api/v1/bookings/{bookingId}

Request:
{
  "action": "change_date",
  "newOutboundDate": "2026-04-16",
  "newReturnDate": "2026-04-23"
}

Response 200:
{
  "bookingId": "booking_001",
  "status": "modified",
  "priceChange": 50,
  "refund": 0,
  "newTotalPrice": 1106,
  "modificationFee": 0
}
```

---

## 4. Data Model / Schema Design

### Database Choice
**Primary: PostgreSQL** for ACID transactions (bookings, inventory)
**Secondary: Cassandra** for high-velocity seat inventory updates
**Search: Elasticsearch** for flight search with filters
**Cache: Redis** for availability cache and sessions
**Data Lake: S3** for historical data and reporting

### Tables

#### airlines
```sql
CREATE TABLE airlines (
  id SERIAL PRIMARY KEY,
  code VARCHAR(3) UNIQUE,
  name VARCHAR(255),
  website VARCHAR(255),
  phone VARCHAR(20),
  alliance VARCHAR(100),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### airports
```sql
CREATE TABLE airports (
  id SERIAL PRIMARY KEY,
  code VARCHAR(3) UNIQUE,
  name VARCHAR(255),
  city VARCHAR(100),
  country VARCHAR(100),
  timezone VARCHAR(50),
  latitude DECIMAL(10, 8),
  longitude DECIMAL(11, 8),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  INDEX(city, code)
);
```

#### aircraft
```sql
CREATE TABLE aircraft (
  id SERIAL PRIMARY KEY,
  model VARCHAR(50) UNIQUE,
  manufacturer VARCHAR(100),
  seatsPerRow INT,
  totalRows INT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### aircraft_cabins
```sql
CREATE TABLE aircraft_cabins (
  id SERIAL PRIMARY KEY,
  aircraft_id INT NOT NULL REFERENCES aircraft(id),
  cabin_name ENUM('economy', 'business', 'first'),
  seat_count INT,
  layout VARCHAR(10),
  pitch INT,
  seat_width INT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(aircraft_id, cabin_name)
);
```

#### flights
```sql
CREATE TABLE flights (
  id SERIAL PRIMARY KEY,
  flight_number VARCHAR(10),
  airline_id INT NOT NULL REFERENCES airlines(id),
  aircraft_id INT NOT NULL REFERENCES aircraft(id),
  departure_airport_id INT NOT NULL REFERENCES airports(id),
  arrival_airport_id INT NOT NULL REFERENCES airports(id),
  scheduled_departure TIMESTAMP NOT NULL,
  scheduled_arrival TIMESTAMP NOT NULL,
  status ENUM('scheduled', 'delayed', 'cancelled', 'completed'),
  stops INT DEFAULT 0,
  distance INT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(airline_id, flight_number, scheduled_departure),
  INDEX(departure_airport_id, arrival_airport_id, scheduled_departure),
  INDEX(scheduled_departure)
);
```

#### seats (Cassandra - high write throughput)
```
CREATE TABLE seats (
  flight_id UUID,
  seat_id TEXT,
  cabin TEXT,
  status TEXT,  -- 'available', 'occupied', 'blocked'
  base_price DECIMAL,
  surge_price DECIMAL,
  locked_until TIMESTAMP,
  locked_by TEXT,
  updated_at TIMESTAMP,
  PRIMARY KEY ((flight_id), seat_id)
);
```

#### pricing
```sql
CREATE TABLE pricing (
  id SERIAL PRIMARY KEY,
  flight_id INT NOT NULL REFERENCES flights(id),
  cabin_name VARCHAR(50),
  base_price DECIMAL(10, 2),
  currency VARCHAR(3),
  available_seats INT,
  total_seats INT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(flight_id, cabin_name),
  INDEX(flight_id)
);
```

#### bookings
```sql
CREATE TABLE bookings (
  id SERIAL PRIMARY KEY,
  confirmation_code CHAR(10) UNIQUE,
  user_id INT,
  outbound_flight_id INT NOT NULL REFERENCES flights(id),
  return_flight_id INT REFERENCES flights(id),
  status ENUM('confirmed', 'pending', 'cancelled') DEFAULT 'confirmed',
  total_passengers INT,
  total_price DECIMAL(10, 2),
  currency VARCHAR(3),
  tax DECIMAL(10, 2),
  payment_id VARCHAR(255),
  payment_status ENUM('pending', 'completed', 'refunded'),
  cabin_class VARCHAR(50),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  cancelled_at TIMESTAMP,
  INDEX(user_id, created_at),
  INDEX(confirmation_code),
  INDEX(outbound_flight_id),
  INDEX(status, created_at)
);
```

#### passengers
```sql
CREATE TABLE passengers (
  id SERIAL PRIMARY KEY,
  booking_id INT NOT NULL REFERENCES bookings(id) ON DELETE CASCADE,
  title VARCHAR(10),
  first_name VARCHAR(100),
  last_name VARCHAR(100),
  date_of_birth DATE,
  nationality VARCHAR(2),
  passport_number VARCHAR(20),
  email VARCHAR(255),
  phone VARCHAR(20),
  outbound_seat VARCHAR(10),
  return_seat VARCHAR(10),
  ticket_number CHAR(13) UNIQUE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### seat_holds
```sql
CREATE TABLE seat_holds (
  id SERIAL PRIMARY KEY,
  flight_id INT NOT NULL REFERENCES flights(id),
  seat_id VARCHAR(10),
  user_id INT,
  session_id VARCHAR(64),
  held_until TIMESTAMP,
  cabin VARCHAR(50),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  INDEX(flight_id, seat_id),
  INDEX(held_until)
);
```

#### price_quotes
```sql
CREATE TABLE price_quotes (
  id SERIAL PRIMARY KEY,
  quote_id VARCHAR(64) UNIQUE,
  search_id VARCHAR(64),
  outbound_flight_id INT NOT NULL REFERENCES flights(id),
  return_flight_id INT REFERENCES flights(id),
  cabin_class VARCHAR(50),
  passengers INT,
  total_price DECIMAL(10, 2),
  tax DECIMAL(10, 2),
  currency VARCHAR(3),
  valid_until TIMESTAMP,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  used BOOLEAN DEFAULT FALSE,
  INDEX(quote_id),
  INDEX(valid_until)
);
```

---

## 5. High-Level Design

### Architecture Diagram
```
                    ┌──────────────────────┐
                    │   Web/Mobile Apps    │
                    │   Search | Booking   │
                    └──────────┬───────────┘
                               │
                    ┌──────────▼───────────┐
                    │  Load Balancer (ALB) │
                    │  Rate Limiting       │
                    └──────────┬───────────┘
                               │
        ┌──────────────────────┼──────────────────────┐
        │                      │                      │
   ┌────▼──────┐      ┌────────▼────────┐      ┌────▼──────┐
   │ Search    │      │  Booking        │      │  Admin    │
   │ Service   │      │  Service        │      │  Service  │
   │ (Go)      │      │  (Go)           │      │  (Node)   │
   └────┬──────┘      └────────┬────────┘      └────┬──────┘
        │                      │                    │
        │                 ┌────┴────┐               │
        │                 │          │               │
   ┌────▼──────┐    ┌─────▼──┐  ┌──▼───┐      ┌────▼──────┐
   │ Redis     │    │Payment │  │Queue │      │  Admin    │
   │ Cache     │    │Service │  │(SQS) │      │ Dashboard │
   └───────────┘    │(Stripe)│  └──────┘      └───────────┘
                    └────────┘
        ┌──────────────────────────────────┐
        │     Data & Transaction Layer      │
        └────────────┬─────────────────────┘
        ┌────────────┼─────────────────────┐
        │            │                     │
   ┌────▼──┐   ┌─────▼──────┐      ┌──────▼──┐
   │ PgSQL │   │ Cassandra  │      │Elastic  │
   │(ACID) │   │ (Inventory)│      │Search   │
   └───────┘   └────────────┘      └─────────┘

        ┌─────────────────────────────────────┐
        │  Airline Integrations (GDS APIs)    │
        │  Amadeus | Sabre | Galileo | Apollo│
        └─────────────────────────────────────┘

        ┌──────────────────────────────────┐
        │  Monitoring, Logging, Tracing    │
        │  Prometheus | ELK | Jaeger       │
        └──────────────────────────────────┘
```

### Component Table

| Component | Purpose | Technology | Capacity |
|-----------|---------|-----------|----------|
| Load Balancer | Distribute requests | AWS ALB | 100K RPS |
| Search Service | Flight search + filters | Go, multi-threaded | 100K RPS, <300ms |
| Booking Service | Process bookings | Go, event-driven | 10K RPS |
| Payment Service | Payment processing | Stripe/PayPal integration | 10K TPS |
| Admin Service | Manage flights/pricing | Node.js/Express | 1K concurrent |
| PostgreSQL | Booking/flight metadata | Primary + 5 read replicas | 50K QPS |
| Cassandra | Seat inventory | 10-node cluster, RF=3 | 100K writes/sec |
| Elasticsearch | Flight search index | 7-node cluster | 20K QPS |
| Redis | Session + price cache | Cluster mode, 50GB | 500K ops/sec |
| Message Queue | Async tasks | SQS | 100K messages/sec |
| GDS Integration | Airline inventory | Sabre/Amadeus APIs | Real-time sync |

### Core Workflow with Sequence Diagram

**Workflow: Search, select, book, and pay for a flight**

```mermaid
sequenceDiagram
    participant User
    participant API as API Gateway
    participant Search as Search Service
    participant Cache as Redis Cache
    participant ES as Elasticsearch
    participant PgSQL as PostgreSQL
    participant Cassandra as Cassandra (Seats)
    participant Book as Booking Service
    participant Pay as Payment Service
    participant Queue as Message Queue
    participant GDS as GDS/Airline API

    User->>API: Search flights (JFK→LAX, 2026-04-15)
    API->>Search: Query flights
    Search->>Cache: Check cache (origin+dest+date)
    Cache-->>Search: Cache miss
    Search->>ES: Search flight index
    ES->>PgSQL: Get pricing details
    PgSQL-->>ES: Price data
    ES-->>Search: Matched flights
    Search->>Cache: Cache results (10 min TTL)
    Search-->>API: 500 matching flights
    API-->>User: Display options (sorted by price)

    User->>API: View flight details (AA1234)
    API->>Search: Get flight seats
    Search->>Cassandra: Query seats for AA1234
    Cassandra-->>Search: Seat availability
    Search-->>API: Seat map + availability
    API-->>User: Show seat map

    User->>API: Select seats and hold
    API->>Book: Hold seats (flightId, seatIds, 15 min)
    Book->>Cassandra: Lock seats (seat_id, status='held')
    Cassandra-->>Book: Seats locked
    Book->>PgSQL: Create seat_holds record
    PgSQL-->>Book: Hold ID created
    Book->>PgSQL: Generate price quote
    PgSQL-->>Book: Quote ID (valid 30 min)
    Book-->>API: Reservation token
    API-->>User: Show confirmation, hold expiry timer

    User->>API: Complete booking (passenger details + payment)
    API->>Book: POST /bookings with payment method
    Book->>PgSQL: START TRANSACTION
    Book->>PgSQL: Verify seat holds still valid
    PgSQL-->>Book: Holds valid
    Book->>Cassandra: Check seat status (re-verify)
    Cassandra-->>Book: Seats still held
    Book->>Pay: Charge payment (idempotency_key)
    Pay-->>Book: Payment successful
    Book->>PgSQL: Create booking record
    PgSQL-->>Book: bookingId=001
    Book->>Cassandra: Update seats to 'occupied'
    Cassandra-->>Book: Seats marked occupied
    Book->>PgSQL: Delete seat_holds + quote
    Book->>PgSQL: Insert passengers + ticket numbers
    PgSQL-->>Book: COMMIT
    Book->>Cache: Invalidate flight availability
    Book->>Queue: Enqueue confirmation email + ticket
    Book-->>API: Booking confirmed
    API-->>User: Show confirmation code (ABC123)

    Queue->>GDS: Post booking to airline (real-time)
    GDS-->>Queue: Booking acknowledged
    Queue->>Queue: Send confirmation email (async)
```

### Step-by-Step Workflow

1. **Search Phase**
   - User enters origin, destination, date, passengers
   - Search Service queries Redis cache (60-second TTL)
   - Cache miss → queries Elasticsearch for flights
   - Elasticsearch returns flights matching filters
   - Pricing data fetched from PostgreSQL
   - Results cached and returned (sorted by price/duration)

2. **Selection Phase**
   - User views flight details
   - Cassandra queries real-time seat inventory
   - Seat availability displayed with dynamic pricing
   - User selects seats
   - Booking Service locks seats in Cassandra (15-minute hold)
   - Price quote generated and cached (30-minute validity)

3. **Booking Phase**
   - User enters passenger details and payment method
   - Booking Service validates seat holds (still active)
   - Payment processed through Stripe with idempotency key
   - Database transaction:
     - Create booking record
     - Mark seats as occupied in Cassandra
     - Generate ticket numbers (13-digit IATA standard)
     - Create passenger records
     - Delete hold records
   - Cache invalidated (availability changed)

4. **Confirmation Phase**
   - Booking ID and confirmation code returned
   - Async: Send email with booking details and ticket PDF
   - Async: Post booking to airline GDS (Sabre/Amadeus)
   - Airline inventory synced in real-time
   - User receives email with itinerary and e-ticket

---

## 6. Deep Dive

### 6.1 Seat Inventory Management at Scale

**Challenge**: Handle 100M seat status updates across 300K flights daily

| Approach | Pros | Cons | Fit |
|----------|------|------|-----|
| **Relational DB (PostgreSQL)** | ACID, transactional | Slow writes (1-2K TPS) | Not for high velocity |
| **Cassandra (our choice)** | High-write throughput (100K TPS), distributed | Eventual consistency | Perfect for inventory |
| **Redis only** | Very fast | No persistence, memory limits | Session cache only |
| **HBase** | Distributed, persistent | Complex ops | Alternative, slower |

**Chosen: Cassandra with eventual consistency + confirmation locks**

```
Cassandra schema:
CREATE TABLE seats (
  flight_id UUID,
  seat_id TEXT,
  cabin TEXT,
  status TEXT,
  locked_until TIMESTAMP,
  locked_by TEXT,
  PRIMARY KEY ((flight_id), seat_id)
) WITH CLUSTERING ORDER BY (seat_id ASC);

Write flow:
1. User selects seat 12A
2. Cassandra: INSERT seats SET status='held', locked_until=15min FROM NOW, locked_by=session_123
3. Response to user: "Hold confirmed"
4. User completes payment
5. Cassandra: UPDATE seats SET status='occupied', locked_by=booking_001
6. If user abandons: cron job expires holds, sets status='available'

Consistency guarantee:
- Strong consistency for payment (PostgreSQL transaction)
- Eventual consistency for seat status (OK because holds + expiry)
- No double-bookings because payment is atomic in PostgreSQL
```

**Performance**:
- Seat write throughput: 100K TPS (distributed across 10 nodes)
- Latency: P99 <50ms
- Availability: 99.99% (RF=3)

---

### 6.2 Multi-Step Price Quoting & Surge Pricing

**Challenge**: Prices change during search, hold, and booking. Prevent overbooking and arbitrage.

| Strategy | Pros | Cons | Trade-off |
|----------|------|------|----------|
| **Static pricing (search time)** | Simple | Arbitrage risk if delayed booking | Early stage |
| **Dynamic with quote lock** | Prevents arbitrage | Quote expiry complexity | Our choice |
| **Hold price until payment** | User-friendly | System overhead, inventory cost | Alternative |
| **Surge pricing (demand-based)** | Revenue optimization | Complex, user friction | Premium version |

**Chosen: Price Quote with 30-minute validity**

```sql
-- Create price quote at search time
INSERT INTO price_quotes VALUES (
  quote_id='quote_abc123',
  outbound_flight_id=123,
  cabin_class='economy',
  passengers=2,
  base_price_per_pax=250,
  tax=25,
  total_price=550,
  valid_until=NOW() + INTERVAL '30 minutes',
  used=FALSE
);

-- Verify quote at booking time
SELECT * FROM price_quotes
WHERE quote_id='quote_abc123'
AND valid_until > NOW()
AND used=FALSE;

-- If valid: use this price and mark used=TRUE
-- If expired: user must search again (prices may have changed)
-- If used: user already booked (idempotent)
```

**Surge pricing logic** (optional enhancement):
```python
def calculate_price(flight_id, cabin, current_available_seats):
    base_price = get_base_price(flight_id, cabin)

    # Surge multiplier based on availability
    occupancy = (total_seats - available_seats) / total_seats
    if occupancy > 0.9:
        surge_multiplier = 1.5  # 50% markup
    elif occupancy > 0.7:
        surge_multiplier = 1.25  # 25% markup
    else:
        surge_multiplier = 1.0   # No surge

    return base_price * surge_multiplier
```

**Quote Lifecycle**:
- Created: After search, price locked for 30 minutes
- Used: Once payment completes, marked used
- Expired: Cron job deletes after 30 minutes
- Rebooked: User must accept new price if quote expires

---

### 6.3 Idempotent Payment & Booking Creation

**Challenge**: Network failures may cause duplicate bookings or failed payments

| Approach | Pros | Cons | Choice |
|----------|------|------|--------|
| **Naive retry** | Simple | Double charges | Never |
| **Idempotency keys** | Atomic, provider support | Requires provider | Our choice |
| **Database uniqueness** | Prevents duplicates | Doesn't refund overcharge | Fallback |
| **Saga pattern** | Distributed orchestration | Complex, distributed | Overkill |

**Chosen: Stripe Idempotency Key + Database constraint**

```python
def create_booking(request, payment_method, quote_id):
    booking_id = generate_uuid()
    idempotency_key = f"booking_{booking_id}_{quote_id}"

    try:
        # Step 1: Charge with idempotency key
        payment = stripe.Charge.create(
            amount=55000,  # cents
            currency='usd',
            source=payment_method_id,
            metadata={'booking_id': booking_id},
            idempotency_key=idempotency_key
        )
        payment_id = payment['id']

        # Step 2: Database transaction
        with db.transaction():
            # Verify price quote still valid
            quote = db.query(
                "SELECT * FROM price_quotes WHERE id=? AND valid_until > NOW()",
                quote_id
            )
            if not quote:
                stripe.Refund.create(charge=payment_id)
                raise QuoteExpiredException()

            # Create booking
            booking = db.insert('bookings', {
                'id': booking_id,
                'payment_id': payment_id,
                'status': 'confirmed',
                'price_quote_id': quote_id
            })

            # Update quote
            db.update('price_quotes', {'used': True}, quote_id)

            # Update Cassandra seats
            cassandra.update_seats(flight_id, seats, 'occupied')

        return booking_id

    except StripeError as e:
        # Check if charge already succeeded (via idempotency)
        existing = stripe.Charge.list(
            idempotency_key=idempotency_key
        )
        if existing:
            # Use existing charge, complete booking
            return create_booking_from_payment(existing[0])
        else:
            # Real error, log and retry later
            queue.enqueue('retry_booking', request)
            raise
```

**Guarantees**:
- Exactly-once payment via Stripe idempotency
- Exactly-once booking via database UNIQUE constraint
- No orphaned bookings (payment ↔ booking locked together)
- Safe retry up to 30 days (Stripe retention)

---

## 7. Scalability & Performance

### Horizontal Scaling Strategy

**Search Service**
```
Bottleneck: Elasticsearch query time
Solution: Scale search instances (50+)
- Load balance across 50 nodes
- Elasticsearch cluster: 15 nodes (3 master, 12 data)
- Replication: 2 replicas per shard
- Sharding: 5 shards per index
- Throughput: 100K RPS achieved
```

**Booking Service**
```
Bottleneck: Database write throughput
Solution: Horizontal sharding + Cassandra
- Cassandra: 10 nodes, RF=3
- Seat inventory: Cassandra (eventual consistency)
- Bookings: PostgreSQL (sharded by booking_id % 100)
- Payment: Stripe (external, scales independently)
- Throughput: 10K bookings/second
```

**Cassandra Optimization**
```
Partition key: flight_id (spreads across 10 nodes)
Clustering key: seat_id (allows range queries)
Replication: RF=3 (survive 2 node failures)
Consistency: LOCAL_QUORUM (strong enough for this use case)
Write cache: 512MB per node
Read cache: 256MB per node
```

**Search Caching**
```
Cache hit targets:
- Popular route cache: 80% of searches (2000 routes)
- Redis cluster: 10 nodes, 16GB each = 160GB
- TTL: 60 seconds (prices change slowly)
- Eviction: LRU when full
```

### Optimization Techniques

**Database**
- Connection pooling: PgBouncer, 500 connections
- Batch inserts: 1000 passenger inserts per query
- Read replicas: 5 replicas for reporting/admin
- Partition pruning: Search by date ranges efficiently

**Cassandra**
- Batch updates: 100 seat updates per batch
- Tombstone cleanup: TTL=7 days for hold records
- Compaction: LeveledCompactionStrategy
- Bloom filters: Reduce disk seeks by 99%

**Elasticsearch**
- Index rotation: Create new index daily
- Refresh interval: 30 seconds (trade-off consistency/speed)
- Segment merging: Auto-merge background
- Filter cache: Cache common queries (destination=LAX)

**API**
- gzip compression: 60% response size reduction
- Pagination: Cursor-based pagination (limit 50 results)
- CDN: Cache static content (airport codes, airline logos)
- Lazy loading: Images load on-demand

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios

| Scenario | Impact | Detection | Recovery |
|----------|--------|-----------|----------|
| **Cassandra node down** | Reduced capacity | Consistent hash rehash | Auto-replica promotion (1s) |
| **PostgreSQL primary down** | No bookings | Heartbeat fail | Promote replica (5s) |
| **Elasticsearch down** | Search fails | Cluster status | Fallback to Redis cache |
| **Payment API timeout** | Booking fails | Timeout >30s | Queue + retry exponential |
| **GDS API down** | Booking not sent to airline | Response timeout | Async retry (every 5 min) |
| **Double charge** | Payment duplicate | Idempotency check | Detect + manual refund |
| **Seat overbooking** | More bookings than seats | Nightly audit | Refund + rebooking |
| **Price quote expired** | Booking with old price | Quote age check | Reject + reprice |

### Data Durability & Consistency

**PostgreSQL**
- Write-Ahead Logging (WAL): All writes persist before ack
- Synchronous replication: Wait for replica ack
- Point-in-time recovery: 90-day backup retention
- RTO: 5 minutes (promote replica)
- RPO: 0 seconds (sync replication)

**Cassandra**
- Replication factor: RF=3 (survive 2 node failures)
- Consistency level: LOCAL_QUORUM writes + reads
- Commit log: Persist before acknowledging
- Snapshot: Daily full backup to S3
- RTO: 10 minutes (resync from replicas)
- RPO: ~1 minute (eventual consistency)

**Backup Strategy**
```
PostgreSQL:
- Continuous WAL archiving to S3
- Daily snapshots (full backup)
- Weekly cross-region copies
- Monthly cold storage (Glacier)

Cassandra:
- Daily snapshots + WAL
- Backup to S3 + separate region
- Recovery test: weekly restore validation
```

### Availability SLA

**Target: 99.99% uptime (52 minutes/year downtime)**

```
Component reliability:
- Load Balancer: 99.99% (multi-AZ)
- Search Service: 99.95% (auto-scaling)
- Booking Service: 99.99% (ACID DB)
- PostgreSQL: 99.99% (sync replica)
- Cassandra: 99.99% (RF=3)
- Stripe: 99.95%

Combined: ~99.95% realistically
Improved via:
- Circuit breakers (prevent cascading failures)
- Bulkheads (isolate services)
- Graceful degradation (search cache fallback)
- Health checks (aggressive failover)
```

---

## 9. Monitoring & Observability

### Key Metrics

| Metric | Target | Alert | Tool |
|--------|--------|-------|------|
| **Search p99 latency** | <300ms | >600ms | Prometheus |
| **Booking p99 latency** | <500ms | >1000ms | Prometheus |
| **Booking error rate** | <0.05% | >0.1% | Prometheus |
| **Payment success rate** | >99.5% | <99% | Stripe webhooks |
| **Seat inventory sync** | <5s | >30s lag | Custom metric |
| **Cassandra p99 write** | <50ms | >100ms | Cassandra metrics |
| **PostgreSQL replication lag** | <100ms | >500ms | Datadog |
| **Elasticsearch query time** | <100ms | >200ms | ES monitoring |
| **Queue depth** | <1000 msgs | >5000 | SQS metrics |
| **Cache hit ratio** | >80% | <70% | Redis INFO |
| **GDS sync success** | >99% | <99% | Custom counter |

### Logging & Tracing

**Structured Logging** (ELK)
```json
{
  "timestamp": "2026-03-17T10:30:45Z",
  "service": "booking-service",
  "level": "info",
  "request_id": "req_abc123",
  "user_id": "user_456",
  "event": "booking_confirmed",
  "booking_id": "booking_001",
  "passengers": 2,
  "total_price": 1056,
  "duration_ms": 342
}
```

**Distributed Tracing** (Jaeger)
```
Booking request trace:
  booking-service (entry) 342ms
    ├─ PostgreSQL transaction 180ms
    │  └─ Verify quote 10ms
    │  └─ Create booking 15ms
    │  └─ Insert passengers 20ms
    ├─ Stripe charge 80ms
    ├─ Cassandra seat update 60ms
    └─ Queue enqueue 5ms
```

**Real-time Alerts**
- Slack notifications for error spikes
- PagerDuty escalation for critical issues
- Dashboards: Grafana (metrics) + Kibana (logs)

---

## 10. Trade-offs & Alternatives

| Decision | Choice | Rationale | Alternative |
|----------|--------|-----------|-------------|
| **Seat inventory DB** | Cassandra (eventual) | 100K TPS throughput | PostgreSQL (too slow) |
| **Booking transactions** | PostgreSQL (strong) | ACID guarantee | NoSQL (consistency issues) |
| **Search indexing** | Elasticsearch | Complex filters + geo | SQL full-text (limited) |
| **Price quoting** | 30-min validity | Balance UX + arbitrage | Hold until payment (overhead) |
| **Payment provider** | Stripe | Idempotency API | Custom integration (risky) |
| **Seat locking** | Hold token (15 min) | Prevent but not too long | Pessimistic (reduces throughput) |
| **GDS integration** | Real-time API | Instant confirmation | Batch sync (delays) |
| **Sharding key** | booking_id | Even distribution | flight_id (hot flights) |
| **Cache TTL** | 60 seconds | Prices update slowly | 5 minutes (stale data) |
| **Replication factor** | RF=3 (Cassandra) | Survive 2 failures | RF=2 (cost, risk) |

---

## 11. Summary

The Flight Booking System handles 100K searches per second and 10K bookings per second at peak by separating concerns: Elasticsearch for fast search, Cassandra for high-velocity seat inventory, and PostgreSQL for ACID bookings. Pricing is protected via quote tokens valid for 30 minutes, preventing arbitrage while avoiding complex holding logic. Payments use Stripe's idempotency keys for exactly-once guarantees. Seats are locked in Cassandra with 15-minute holds that expire automatically, and Cassandra's RF=3 provides strong availability. The system achieves 99.99% uptime through multi-region redundancy, health checks, and graceful degradation (search cache fallback if Elasticsearch fails).

---

## 12. References

- Cassandra Design Patterns: https://cassandra.apache.org/doc/latest/
- Stripe Idempotent Requests: https://stripe.com/docs/api/idempotent_requests
- Elasticsearch Scalability: https://www.elastic.co/guide/en/elasticsearch/reference/current/
- IATA Ticketing Standards: https://www.iata.org/
- Google SRE Book (Reliability): https://sre.google/books/
- Designing Data-Intensive Applications by Martin Kleppmann
- Building Microservices by Sam Newman
- PostgreSQL High Availability: https://www.postgresql.org/docs/current/high-availability.html
