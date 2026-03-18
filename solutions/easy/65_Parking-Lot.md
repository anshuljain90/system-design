# System Design: Parking Lot Management System

## 1. Requirements Clarification

### Functional Requirements
- Display available parking spaces in real-time
- Reserve parking space for specified duration
- Check-in vehicle at entry gate
- Check-out vehicle at exit gate
- Calculate and collect parking fees
- Track vehicle location and history
- Support multiple payment methods
- Allocate nearest available space
- Manage handicap/reserved spaces
- Generate reports and analytics

### Non-Functional Requirements
- **Latency**: < 500ms for space search and allocation
- **Availability**: 99.95% uptime (mission-critical system)
- **Throughput**: 10K+ transactions per hour per floor
- **Scalability**: Support 100K+ spaces across multiple lots
- **Cost**: Optimize space utilization (target > 85%)
- **Accuracy**: Zero double-booking of spaces
- **Reliability**: Survive hardware/network failures
- **Auditability**: Complete payment and vehicle tracking logs

### Out of Scope
- Dynamic pricing based on demand
- Autonomous vehicle parking
- EV charging management
- Traffic flow optimization
- Mobile app push notifications
- Third-party parking integration

---

## 2. Back-of-the-Envelope Estimation

### Scale Assumptions
- **Parking Lot Size**: 5,000 spaces (large urban lot)
- **Lot Levels/Floors**: 10 levels (500 spaces per floor)
- **Peak Hours**: 7am-10am and 4pm-7pm
- **Average Stay Duration**: 4 hours
- **Vehicle Turnover**: 5-6 vehicles per space per day
- **Occupancy Target**: 85% (optimal utilization)
- **Peak Concurrent Transactions**: 500 vehicles entering/exiting per hour

### Active Spaces Calculation
```
Occupancy = 5,000 spaces × 85% = 4,250 occupied spaces
Average stay = 4 hours
Daily throughput = 4,250 spaces × (24 hours / 4 hours) = 25,500 vehicle-days

Peak hour transactions:
= 25,500 vehicles/day ÷ 24 hours = 1,062 vehicles/hour
Peak rate: ~300 vehicles/hour in peak windows (7-10am, 4-7pm)
Per entry/exit gate: ~30-50 vehicles/hour
Number of entry gates: 10 (to handle 300-500 vehicles/hour)
```

### Storage Requirements
```
Real-time State (in-memory):
- Space status (5,000 × 100 bytes) = 500 KB
- Active reservations (4,250 × 200 bytes) = 850 KB
- Vehicle tracking (4,250 × 150 bytes) = 637 KB
- Total real-time: ~2 MB

Historical Data (daily):
- Payment transactions (1,000/hour × 24) = 24K transactions
- Vehicle entry/exit logs: 2 × 25,500 = 51,000 log entries
- Per transaction: ~500 bytes
- Daily size: (24K × 500) + (51K × 200) = 22 GB per day
- Yearly: 22 GB × 365 = ~8 TB
```

### Network & Communication
```
Peak bandwidth requirements:
- Space queries: 500 concurrent users × 10 KB/sec = 5 MB/sec
- Payment processing: 500 transactions/hour × 2 KB = 1 MB/hour
- IoT sensors: 5,000 sensors × 100 bytes/10 sec = 50 KB/sec
- Total peak: ~5 MB/sec (40 Mbps)

Latency budget:
- Space allocation: < 200ms
- Payment processing: < 3 seconds
- Entry gate: < 5 seconds (vehicle wait)
- Exit gate: < 10 seconds (vehicle wait)
```

---

## 3. API Design

### REST API Endpoints

#### Space Search & Availability
```
GET /parking/available-spaces
Query params:
  level?: 1-10
  type?: standard, handicap, reserved
  sort?: distance, price

Response (200 OK):
{
  "available_spaces": [
    {
      "space_id": "L5-A-23",
      "level": 5,
      "section": "A",
      "number": 23,
      "type": "standard",
      "location": {
        "lat": 37.7749,
        "lng": -122.4194
      },
      "distance_to_entrance": 50,  // meters
      "price_per_hour": 3.50,
      "accessible": true
    },
    {
      "space_id": "L5-A-24",
      "level": 5,
      "section": "A",
      "number": 24,
      "type": "standard",
      "distance_to_entrance": 55,
      "price_per_hour": 3.50
    }
  ],
  "total_available": 1250,
  "occupancy_rate": 0.75
}

Response (503 Service Unavailable):
{
  "error": "SYSTEM_TEMPORARILY_UNAVAILABLE",
  "message": "Space detection system offline"
}
```

#### Parking Space Reservation
```
POST /parking/reserve
Request:
{
  "license_plate": "ABC123",
  "vehicle_type": "sedan",
  "duration_minutes": 240,
  "preferred_location": {
    "level": 3,
    "section": "A"
  }
}

Response (201 Created):
{
  "reservation_id": "res_abc123def456",
  "space_id": "L3-A-45",
  "license_plate": "ABC123",
  "entry_time": "2026-03-17T10:30:00Z",
  "exit_time": "2026-03-17T14:30:00Z",
  "duration_minutes": 240,
  "price": 14.00,
  "status": "confirmed",
  "barcode": "QR_CODE_DATA",
  "directions": "Enter via North Gate, Level 3, Section A"
}

Response (409 Conflict):
{
  "error": "NO_SPACES_AVAILABLE",
  "message": "No spaces available matching your criteria",
  "nearest_lot": "Lot B - 5 minutes away"
}
```

#### Vehicle Entry (Gate)
```
POST /parking/entry
Request:
{
  "license_plate": "ABC123",
  "gate_id": "GATE_NORTH_1",
  "timestamp": "2026-03-17T10:31:00Z"
}

Response (200 OK):
{
  "entry_id": "entry_abc123",
  "reservation_id": "res_abc123def456",
  "space_id": "L3-A-45",
  "parking_duration": 240,
  "rate": 3.50,
  "estimated_fee": 14.00,
  "access_granted": true,
  "gate_action": "RAISE_BARRIER"
}

Response (403 Forbidden):
{
  "error": "NO_RESERVATION",
  "message": "License plate ABC123 has no valid reservation",
  "action": "DENY_ENTRY"
}
```

#### Vehicle Exit (Gate)
```
POST /parking/exit
Request:
{
  "license_plate": "ABC123",
  "gate_id": "GATE_EXIT_1",
  "timestamp": "2026-03-17T14:45:00Z"
}

Response (200 OK):
{
  "exit_id": "exit_abc123",
  "entry_time": "2026-03-17T10:31:00Z",
  "exit_time": "2026-03-17T14:45:00Z",
  "duration_minutes": 254,
  "rate": 3.50,
  "total_fee": 14.85,
  "overtime_fee": 0.85,
  "amount_due": 14.85,
  "payment_required": true,
  "accepted_methods": ["card", "cash", "mobile_pay"]
}
```

#### Process Payment
```
POST /parking/payment
Request:
{
  "exit_id": "exit_abc123",
  "amount": 14.85,
  "method": "credit_card",
  "card_token": "tok_visa_xyz",
  "email": "user@example.com"
}

Response (200 OK):
{
  "payment_id": "pay_abc123",
  "exit_id": "exit_abc123",
  "amount": 14.85,
  "status": "completed",
  "receipt": {
    "entry_time": "2026-03-17T10:31:00Z",
    "exit_time": "2026-03-17T14:45:00Z",
    "duration": "4h 14m",
    "rate": "$3.50/hour",
    "subtotal": 14.00,
    "tax": 0.85,
    "total": 14.85
  },
  "receipt_url": "https://receipts.example.com/receipt_abc123.pdf"
}

Response (402 Payment Required):
{
  "error": "PAYMENT_FAILED",
  "message": "Card declined"
}
```

#### Real-time Space Status (WebSocket)
```
WS /parking/spaces/subscribe
{
  "action": "subscribe",
  "levels": [1, 2, 3],
  "space_types": ["standard", "handicap"]
}

Server sends updates:
{
  "event": "space_status_changed",
  "space_id": "L1-A-45",
  "status": "occupied",
  "timestamp": "2026-03-17T10:31:00Z"
}
```

---

## 4. Data Model / Schema Design

### Core Tables

#### Parking Spaces (Static/Semi-Static)
```sql
CREATE TABLE parking_spaces (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  space_code VARCHAR(20) UNIQUE NOT NULL,  -- L5-A-23
  level INT NOT NULL CHECK (level >= 1 AND level <= 10),
  section CHAR(1) NOT NULL CHECK (section >= 'A' AND section <= 'Z'),
  space_number INT NOT NULL,
  type VARCHAR(20) NOT NULL,  -- standard, handicap, reserved, compact, electric
  width_meters DECIMAL(4,2),
  length_meters DECIMAL(4,2),
  location_x INT,  -- x-coordinate on floor map (pixels)
  location_y INT,  -- y-coordinate on floor map (pixels)
  latitude DECIMAL(10, 8),
  longitude DECIMAL(11, 8),
  is_accessible BOOLEAN DEFAULT FALSE,
  distance_to_entrance_meters INT,
  base_price_per_hour DECIMAL(5, 2),
  max_vehicle_height_cm INT,
  has_charging_outlet BOOLEAN DEFAULT FALSE,
  status VARCHAR(20) DEFAULT 'operational',  -- operational, maintenance, blocked
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),

  INDEX idx_level_section (level, section),
  INDEX idx_type (type),
  INDEX idx_status (status),
  UNIQUE (level, section, space_number)
);

Total records: 5,000 spaces
```

#### Space Status (Real-time)
```sql
CREATE TABLE space_status (
  space_id UUID PRIMARY KEY REFERENCES parking_spaces(id),
  status VARCHAR(20) NOT NULL,  -- available, occupied, reserved, maintenance
  occupied_by_vehicle_id UUID,
  last_occupied_time TIMESTAMP,
  last_vacated_time TIMESTAMP,
  current_reservation_id UUID,
  updated_at TIMESTAMP DEFAULT NOW(),
  sensor_battery_percent INT,
  sensor_last_ping TIMESTAMP,

  FOREIGN KEY (occupied_by_vehicle_id) REFERENCES vehicles(id),
  INDEX idx_status (status),
  INDEX idx_updated_at (updated_at)
);

Note: Use Redis for real-time status (in-memory, millisecond updates)
Database for historical state changes
```

#### Reservations
```sql
CREATE TABLE reservations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  license_plate VARCHAR(20) NOT NULL,
  vehicle_id UUID REFERENCES vehicles(id),
  space_id UUID NOT NULL REFERENCES parking_spaces(id),
  user_id UUID,
  phone_number VARCHAR(20),
  email VARCHAR(255),
  reserved_start TIMESTAMP NOT NULL,
  reserved_end TIMESTAMP NOT NULL,
  estimated_fee DECIMAL(8, 2),
  status VARCHAR(20) NOT NULL,  -- confirmed, in_progress, completed, cancelled
  payment_method VARCHAR(50),
  qr_code VARCHAR(500),  -- Base64-encoded QR code
  barcode VARCHAR(100),  -- Barcode for gate entry
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  cancelled_at TIMESTAMP,

  INDEX idx_license_plate (license_plate),
  INDEX idx_space_id (space_id),
  INDEX idx_reserved_start (reserved_start),
  INDEX idx_status (status)
);
```

#### Vehicle Entries
```sql
CREATE TABLE vehicle_entries (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  reservation_id UUID REFERENCES reservations(id),
  license_plate VARCHAR(20) NOT NULL,
  vehicle_id UUID REFERENCES vehicles(id),
  entry_gate_id VARCHAR(20) NOT NULL,
  entry_timestamp TIMESTAMP NOT NULL DEFAULT NOW(),
  verified BOOLEAN DEFAULT TRUE,
  camera_photo_url VARCHAR(500),  -- License plate recognition photo
  entry_officer VARCHAR(100),
  notes TEXT,

  INDEX idx_license_plate (license_plate),
  INDEX idx_entry_timestamp (entry_timestamp),
  INDEX idx_reservation_id (reservation_id)
);

Daily entries: ~25,500 records
```

#### Vehicle Exits
```sql
CREATE TABLE vehicle_exits (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  entry_id UUID REFERENCES vehicle_entries(id),
  reservation_id UUID REFERENCES reservations(id),
  license_plate VARCHAR(20) NOT NULL,
  vehicle_id UUID REFERENCES vehicles(id),
  exit_gate_id VARCHAR(20) NOT NULL,
  exit_timestamp TIMESTAMP NOT NULL DEFAULT NOW(),
  duration_minutes INT,
  camera_photo_url VARCHAR(500),
  exit_officer VARCHAR(100),
  notes TEXT,

  FOREIGN KEY (entry_id) REFERENCES vehicle_entries(id),
  INDEX idx_license_plate (license_plate),
  INDEX idx_exit_timestamp (exit_timestamp),
  INDEX idx_reservation_id (reservation_id)
);

Example calculation:
- Entry: 10:30 AM
- Exit: 2:45 PM
- Duration: 255 minutes (4 hours 15 minutes)
- Rate: $3.50/hour
- Fee: (255/60) × $3.50 = $14.87 + overtime (15 min) = $14.87
```

#### Payment Transactions
```sql
CREATE TABLE payments (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  exit_id UUID NOT NULL REFERENCES vehicle_exits(id),
  reservation_id UUID REFERENCES reservations(id),
  user_id UUID,
  amount DECIMAL(8, 2) NOT NULL,
  currency VARCHAR(3) DEFAULT 'USD',
  payment_method VARCHAR(50) NOT NULL,  -- card, cash, mobile_pay, subscription
  card_last_4 VARCHAR(4),
  transaction_id VARCHAR(100),  -- From payment processor
  status VARCHAR(20) NOT NULL,  -- pending, completed, failed, refunded
  processor VARCHAR(50),  -- stripe, square, paypal
  receipt_url VARCHAR(500),
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  processed_at TIMESTAMP,
  refund_id VARCHAR(100),
  refund_amount DECIMAL(8, 2),

  INDEX idx_exit_id (exit_id),
  INDEX idx_status (status),
  INDEX idx_created_at (created_at)
);

Monthly volume: ~750K transactions
Monthly revenue: 750K × avg $12 = $9M
```

#### Vehicles
```sql
CREATE TABLE vehicles (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  license_plate VARCHAR(20) UNIQUE NOT NULL,
  make VARCHAR(50),
  model VARCHAR(50),
  color VARCHAR(30),
  vehicle_type VARCHAR(20),  -- sedan, suv, truck, motorcycle, electric
  height_cm INT,
  width_cm INT,
  length_cm INT,
  owner_name VARCHAR(100),
  owner_phone VARCHAR(20),
  owner_email VARCHAR(255),
  registration_expiry DATE,
  is_banned BOOLEAN DEFAULT FALSE,
  ban_reason TEXT,
  total_visits INT DEFAULT 0,
  first_visit TIMESTAMP,
  last_visit TIMESTAMP,
  created_at TIMESTAMP DEFAULT NOW(),

  INDEX idx_license_plate (license_plate),
  INDEX idx_is_banned (is_banned)
);

Sample records: ~500K unique vehicles (tracking repeat users)
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌──────────────────────────────────────────────────────────────────┐
│                    CLIENT INTERFACES                              │
│  (Entry Gates, Exit Gates, Reservation Portal, Mobile App)       │
└────────────────────┬─────────────────────────────────────────────┘
                     │
       ┌─────────────┼─────────────┐
       │             │             │
   ┌───▼────────┐ ┌──▼────────┐ ┌──▼────────┐
   │ API Gateway│ │ Gate      │ │ IoT       │
   │ (Kong)     │ │ Controller│ │ Sensors   │
   │ (Rate Limit│ │ (Edge)    │ │ (Camera)  │
   │  Auth)     │ │           │ │           │
   └───┬────────┘ └──┬────────┘ └──┬────────┘
       │             │             │
       └─────────────┼─────────────┘
                     │
        ┌────────────▼────────────┐
        │    Parking Service      │
        │  (20 instances)         │
        ├────────────────────────┤
        │ - Space allocation      │
        │ - Reservation mgmt      │
        │ - Payment processing    │
        │ - Vehicle tracking      │
        │ - Analytics             │
        └────────┬───────────────┘
                 │
        ┌────────┴──────────────────┐
        │                           │
    ┌───▼──────────┐        ┌──────▼─────────┐
    │ Redis Cache  │        │  PostgreSQL    │
    │ (Real-time   │        │  (Persistent)  │
    │  Space Status│        │  (Multi-AZ)    │
    │  Reservations)        │  (5TB archive) │
    └───┬──────────┘        └──────┬─────────┘
        │                          │
    ┌───▼──────────────────────────▼───┐
    │   Message Queue (SQS/RabbitMQ)    │
    │  - Payment processing (async)      │
    │  - Report generation               │
    │  - Email notifications             │
    │  - Analytics pipeline              │
    └─────────────────────────────────────┘
        │
    ┌───▼──────────────────────────────┐
    │  Third-party Services             │
    │  - Payment processor (Stripe)     │
    │  - SMS/Email (Twilio/SES)         │
    │  - License plate recognition (AI) │
    │  - Mobile payment (Apple/Google)  │
    └───────────────────────────────────┘


Per-Floor Architecture:

┌─────────────────────────────────────────┐
│  Level 3 (500 parking spaces)           │
├─────────────────────────────────────────┤
│                                         │
│  ┌───────────────────────────────────┐ │
│  │  Sensor Network (500 sensors)     │ │
│  │  - Occupancy detection (IR)       │ │
│  │  - Temperature/humidity           │ │
│  │  - Battery status                 │ │
│  │  - Mesh network (250 m range)     │ │
│  └─────────┬───────────────────────┘ │
│            │                         │
│  ┌─────────▼──────────────────────┐ │
│  │ Edge Gateway (per floor)        │ │
│  │ - Aggregates sensor data        │ │
│  │ - Local caching (100ms updates) │ │
│  │ - Backup control (if DB down)   │ │
│  └──────────┬─────────────────────┘ │
│             │                        │
│  ┌──────────▼────────────────────┐ │
│  │ Entry/Exit Gates (x2)         │ │
│  │ - Barrier control             │ │
│  │ - License plate recognition   │ │
│  │ - Ticket dispenser            │ │
│  │ - Payment terminal            │
│  └──────────────────────────────┘ │
│                                   │
└─────────────────────────────────────┘
```

### Component Table

| Component | Technology | Responsibility | Scaling |
|-----------|-----------|-----------------|---------|
| **API Gateway** | Kong/AWS API Gateway | Authentication, rate limiting, routing | Auto-scales |
| **Parking Service** | Node.js/Go | Space allocation, reservations, payments | 20 instances (stateless) |
| **Gate Controller** | IoT Edge device | Entry/exit control, LPR, payment | 20 controllers (2 per floor) |
| **Sensor Network** | ZigBee/LoRaWAN | Occupancy detection, temperature | 5,000 sensors per lot |
| **Redis Cache** | Redis Cluster | Space status, active reservations | 10 nodes |
| **PostgreSQL** | Multi-AZ | Persistent storage, audit logs | Vertical + read replicas |
| **Message Queue** | RabbitMQ/SQS | Async payments, notifications | Auto-scaling |
| **Payment Processor** | Stripe/Square | Payment processing, settlement | External service |
| **License Plate Recognition** | Tesseract/Commercial AI | Vehicle identification | External service |

### Core Workflow

#### Space Reservation Flow
```mermaid
sequenceDiagram
    participant User as User/Portal
    participant API as API Service
    participant Redis as Redis Cache
    participant DB as PostgreSQL
    participant Payment as Payment Service
    participant Queue as Message Queue

    User->>API: Request available spaces
    API->>Redis: GET available_spaces (level 3)
    Redis->>API: [L3-A-45, L3-A-46, ...]

    API->>API: Sort by distance, calculate fees
    API->>User: Display spaces ($3.50/hour, nearest first)

    User->>API: Reserve L3-A-45 for 4 hours
    API->>DB: Check space availability
    DB->>API: Space available, status=available

    API->>API: Validate duration (max 24 hours)
    API->>API: Calculate fee ($3.50 × 4 = $14.00)

    API->>DB: INSERT reservation (status=pending)
    DB->>API: reservation_id=res_abc123

    API->>Payment: Process payment (pre-auth)
    Payment->>API: Payment ID, authorization

    DB->>DB: UPDATE reservation (status=confirmed)
    API->>Redis: SET space_status L3-A-45 = reserved

    API->>Queue: Publish "reservation.confirmed" event
    Queue->>Queue: Trigger email/SMS notification

    API->>User: Confirmation {reservation_id, space, QR code}
```

#### Vehicle Entry Flow
```mermaid
sequenceDiagram
    participant Vehicle as Vehicle at Gate
    participant Camera as LPR Camera
    participant Controller as Gate Controller
    participant API as API Service
    participant DB as PostgreSQL
    participant Barrier as Barrier

    Vehicle->>Camera: Approaches gate
    Camera->>Camera: Capture license plate image
    Camera->>Camera: OCR recognition → ABC123

    Controller->>API: POST /entry {license_plate: ABC123}
    API->>DB: SELECT reservation WHERE license_plate=ABC123
    DB->>API: reservation_id=res_abc123, space_id=L3-A-45

    API->>API: Verify reservation (not expired, not already checked in)

    alt Reservation valid
        API->>DB: INSERT vehicle_entry {reservation, license_plate}
        DB->>API: entry_id=entry_xyz

        API->>DB: UPDATE space_status (space_id, status=occupied)
        API->>DB: UPDATE reservation (status=in_progress)

        API->>Controller: GRANT_ENTRY
        Controller->>Barrier: Raise barrier
        Barrier->>Vehicle: [Barrier raises]

        API->>Controller: Display "L3-A-45, 4 hours remaining"
    else Reservation expired or not found
        API->>Controller: DENY_ENTRY
        Controller->>Barrier: Keep barrier closed
        Controller->>Vehicle: Display message "No valid reservation"
    end
```

#### Vehicle Exit & Payment Flow
```mermaid
sequenceDiagram
    participant Vehicle as Vehicle at Exit
    participant Camera as LPR Camera
    participant Controller as Gate Controller
    participant API as API Service
    participant DB as PostgreSQL
    participant Payment as Payment Service
    participant Queue as Message Queue

    Vehicle->>Camera: Approaches exit gate
    Camera->>Camera: Capture license plate ABC123
    Controller->>API: POST /exit {license_plate: ABC123}

    API->>DB: SELECT entry WHERE license_plate=ABC123 AND status=in_progress
    DB->>API: entry_id, reservation_id, entry_timestamp

    API->>API: Calculate duration & fee
    API->>DB: INSERT vehicle_exit {entry, duration, fee}
    DB->>API: exit_id=exit_xyz, amount_due=$14.87

    API->>Controller: PAYMENT_REQUIRED {amount: $14.87}
    Controller->>Vehicle: Display amount & payment methods

    Vehicle->>Controller: Tap credit card (contactless)
    Controller->>Payment: Process $14.87 payment
    Payment->>Controller: Payment approved

    API->>DB: UPDATE vehicle_exit (status=paid)
    API->>DB: UPDATE space_status (space_id, status=available)
    API->>DB: UPDATE reservation (status=completed)

    API->>Redis: SET space_status L3-A-45 = available (broadcast)

    API->>Queue: Publish "payment.completed" event
    Queue->>Queue: Generate receipt, send email

    API->>Controller: GRANT_EXIT
    Controller->>Vehicle: Raise barrier
    Controller->>Vehicle: Display "Thank you! Receipt emailed"
```

### Step-by-Step Process

**1. Space Availability Search**
- User requests available spaces (with filters: level, type, distance)
- API queries Redis cache (< 10ms response)
- Redis maintains real-time space status (updated by sensors every 100ms)
- API sorts by distance to entrance, calculates fees
- Returns list of 10-20 recommended spaces
- User selects space

**2. Space Reservation**
- User confirms reservation for selected space
- API verifies space still available (atomic operation)
- Calculate parking fee based on duration and rate
- Process payment (pre-authorization, not full charge)
- Create reservation record in PostgreSQL (status=confirmed)
- Update Redis to mark space as reserved
- Generate QR code and barcode for entry
- Send confirmation email/SMS with space location and directions
- Display to user via portal/app

**3. Vehicle Entry**
- Vehicle approaches entry gate
- License plate recognition camera captures image
- Edge controller calls API with license plate
- API looks up valid reservation for license plate
- Verify reservation not expired, vehicle not already in lot
- Record entry timestamp, gate location, camera photo
- Update space status to occupied in Redis + PostgreSQL
- Raise barrier to allow vehicle through
- Display space location on gate screen or via SMS

**4. Parking Duration**
- Sensors continuously monitor space occupancy
- If vehicle leaves early: calculate refund
- If vehicle stays beyond reservation: track overstay
- Send notification when 30 minutes remain

**5. Vehicle Exit**
- Vehicle approaches exit gate
- License plate recognition captures image
- Edge controller calls API with license plate
- API looks up entry record for license plate
- Calculate parking duration and fee
- Display amount due and payment options
- Vehicle makes payment (card, cash, mobile pay)
- Record exit timestamp, payment transaction
- Update space status to available
- Raise barrier to allow exit
- Send receipt via email

**6. Post-Exit Processing**
- Async task generates detailed receipt (PDF)
- Send receipt email with invoice, vehicle photo
- Update vehicle record (repeat customer tracking)
- Publish events for analytics pipeline
- Archive transaction data

---

## 6. Deep Dive

### Component 1: Space Allocation Algorithm

#### Optimal Allocation Strategy
```
Goal: Minimize distance walked, maximize lot utilization

Algorithm: Weighted Score Selection

For each available space:
  distance_score = 1 - (distance / max_distance)
  price_score = 1 - (price / max_price)
  level_penalty = 0.95 ^ (level - 1)  // Prefer lower levels

  total_score = (0.5 × distance_score) +
                (0.3 × price_score) +
                (0.2 × level_penalty)

Return: Top 5 spaces sorted by score

Example scores:
Space L1-A-01 (50m away, $3.50): 0.95 (best)
Space L1-A-02 (55m away, $3.50): 0.94
Space L2-B-30 (100m away, $2.00): 0.88 (cheaper but farther)
Space L5-Z-50 (200m away, $2.00): 0.65 (too far)
```

#### Handling Double-Booking
```
Race condition: Two users reserve same space simultaneously

Solution: Optimistic Locking with Versioning

1. Get space version from cache/DB
2. User reserves space {space_id, version=V5}
3. DB UPDATE: SET status=reserved WHERE space_id=xyz AND version=V5
4. If UPDATE returns 0 rows: version mismatch (space already reserved)
5. Return error: "Space was just taken, please select another"

Alternative: Pessimistic Locking (slower)
1. LOCK space row in exclusive mode
2. Check if available
3. Reserve space
4. UNLOCK

Recommended: Optimistic (better throughput, rare conflicts)

Implementation:
- Space version = timestamp of last status change
- Redis atomic compare-and-set (GETSET)
- PostgreSQL version column (for durability)
```

#### Trade-offs Table

| Strategy | Latency | Complexity | Fairness | User Experience |
|----------|---------|-----------|----------|-----------------|
| **Nearest-only** | 50ms | Low | Poor (same users get best spaces) | Good |
| **Weighted-score** | 100ms | Medium | Medium (balance factors) | Very Good |
| **Price-based** | 50ms | Low | Good (price incentive) | Moderate |
| **Rotation** | 100ms | High | Excellent (fair) | Complex |

---

### Component 2: Real-time Space Status Management

#### Sensor Technology
```
Occupancy Detection Methods:

1. Magnetic/Inductive Loop (ground embedded)
   - Cost: $200-500 per sensor
   - Accuracy: 99% (no false positives with calibration)
   - Lifespan: 10+ years
   - Maintenance: Occasional recalibration
   - Best for: Permanent installations

2. Infrared (overhead mounted)
   - Cost: $300-800 per sensor
   - Accuracy: 95% (issues with shadows, reflections)
   - Lifespan: 5-7 years
   - Maintenance: Cleaning needed (dust, dirt)
   - Best for: Retrofit installations

3. Video (AI-based)
   - Cost: $5,000+ per camera (covers 10-20 spaces)
   - Accuracy: 98% (with edge AI processing)
   - Lifespan: 5-7 years
   - Maintenance: Lens cleaning
   - Benefit: Provides vehicle photos (enforcement)
   - Best for: Premium lots with security needs

4. Ultrasonic (overhead)
   - Cost: $100-300 per sensor
   - Accuracy: 90% (temperature dependent)
   - Lifespan: 7-10 years
   - Best for: Budget installations
```

#### Real-time Status Update Flow
```
Sensor → Edge Gateway → API → Redis → Broadcast

Latency budget:
- Sensor detection: 100-500ms (hardware dependent)
- Edge gateway processing: 50ms
- API update: 100ms
- Redis write: 10ms
- Broadcast to clients: 100ms (WebSocket)
Total: 300-750ms (typically 400ms)

Throughput:
- 5,000 sensors × 1 update per 10 seconds
- = 500 updates/sec to Redis
- Redis handles easily (50K ops/sec)

Caching strategy:
- Redis memory: space_status:{space_id} → {status, timestamp}
- TTL: None (real-time, constantly updated)
- Pub/Sub: SUBSCRIBE space_status_changes (for WebSocket clients)

Example Redis update:
HSET space_status:L3-A-45 status occupied timestamp 1710701400000 sensor_id sensor_L3_045
PUBLISH space_updates space_L3_A_45_occupied
```

#### Edge Gateway (Per Floor)
```
Responsibilities:
1. Aggregates data from 500 sensors on floor
2. Maintains local cache (in case API unreachable)
3. Controls entry/exit gates
4. Enforces rate limiting on gate operations

Hardware:
- Edge computer: Raspberry Pi 4 or AWS Greengrass device
- Network: WiFi mesh to sensors, Ethernet to main API
- Storage: 100GB SSD (for local cache + logs)
- Power: Battery backup (8 hours)

Reliability:
- If main API down: Continue accepting entries (with backup DB)
- Periodically sync when connection restored
- Degrade gracefully (return offline status, don't accept reservations)
```

---

### Component 3: Payment Processing & Revenue Optimization

#### Pricing Model
```
Base Rate: $3.50 per hour (configurable by location)

Variations:
- Peak hours (7-10am, 4-7pm): $5.00/hour (1.43x multiplier)
- Off-peak (10am-4pm): $2.50/hour (0.71x multiplier)
- Night rate (7pm-7am): $1.50/hour (0.43x multiplier)
- Weekend: $2.00/hour (flat, no peak)

Discounts:
- Monthly subscription: $250/month (unlimited, ~$8/day equivalent)
- Loyalty (10+ visits): 10% discount
- Validation (if business): Free with store receipt

Overstay Fees:
- 15 minutes grace period
- After grace: charged for full hour ($5.00)
- Per hour thereafter: $5.00 (punitive rate)

Example calculation:
Entry: 10:30 AM, Exit: 2:15 PM = 3h 45m
Peak portion (10:30-1pm): 2.5h × $5.00 = $12.50
Off-peak portion (1pm-2:15pm): 1.25h × $2.50 = $3.13
Total: $15.63

Overstay example:
Reserved: 4 hours (10am-2pm) = $14.00
Actual exit: 2:45 PM (45 min over)
Overstay: 45 min - 15 min grace = 30 min
Overstay fee: 1 hour × $5.00 = $5.00
Total: $14.00 + $5.00 = $19.00
```

#### Revenue Optimization
```
Utilization targets:
- 85% occupancy = optimal (high revenue, few search delays)
- < 70% occupancy = lost revenue (raise prices)
- > 95% occupancy = poor experience (lower prices to open capacity)

Price adjustment algorithm:
Daily occupancy rate = (occupied_hours / available_hours) × 100

If occupancy > 90% for 3 consecutive days:
  Increase base rate by 10% (capped at $8/hour)

If occupancy < 60% for 7 consecutive days:
  Decrease base rate by 15% (floored at $1.00/hour)

Revenue impact:
- 5,000 spaces × 4.25 occupancy rate × $3.50 rate × 365 days
- = 5,000 × 0.85 × 3.50 × 365 = $5.37 million annual

With dynamic pricing (average +8%):
- = 5,000 × 0.85 × 3.78 × 365 = $5.80 million
- Additional revenue: $430K per year
```

#### Payment Methods
```
Integrated Payment Methods:
1. Credit/Debit Card: 70% of transactions
   - Visa, Mastercard, Amex
   - Contactless NFC payment
   - Processor: Stripe/Square

2. Mobile Payment: 20% of transactions
   - Apple Pay, Google Pay
   - WeChat Pay, Alipay (international)

3. Cash: 5% of transactions
   - Change making by gate machine
   - Note acceptor (bills only)

4. Subscription/Account: 5% of transactions
   - Pre-paid balance
   - Monthly recurring

Processing:
- Real-time: Card payments (< 3 sec authorization)
- Eventual: Cash reconciliation (end of shift)
- Refunds: Instant for card (if overstayed was system error)
- Dispute resolution: 3-day hold for chargebacks
```

---

## 7. Scalability & Performance

### Scaling per Layer

#### API Service Scaling
```
Single instance capacity: 2K requests/sec
Peak load: 500 concurrent transactions/hour = ~150 RPS
Comfortable capacity: 20 instances × 2K = 40K RPS (25x headroom)

Autoscaling rules:
- Target: 70% CPU utilization
- Scale up: +2 instances if > 70% for 2 minutes
- Scale down: -1 instance if < 30% for 10 minutes
- Min instances: 5 (for HA)
- Max instances: 50 (cost control)
```

#### Redis Cache Scaling
```
Memory usage:
- 5,000 spaces × 200 bytes = 1 MB
- 4,250 occupied/reserved × 500 bytes = 2.1 MB
- Active sessions × 300 bytes = 1.2 MB
- Rate limit keys: 10 MB (sliding window)
- Total: ~15 MB (very small)

Replication:
- No replication needed (can lose and regenerate)
- Single node: 512 MB (sufficient)
- If HA needed: Cluster with 3 nodes (100 MB each)

Refresh rate:
- Every sensor update: 500/sec
- Every API write: 50/sec
- Total: ~550 ops/sec (well below Redis capacity)
```

#### PostgreSQL Scaling
```
Workload:
- 25,500 vehicle entries per day
- 25,500 vehicle exits per day
- 25,500 payment transactions per day
- Total: ~76,500 writes/day = ~1 write per second
- Reads: 500/sec (space availability checks)
- Total: ~500 queries/sec

Single instance capacity: 5K queries/sec (conservative)
With 1 query/sec writes: Very comfortable

Scaling strategy:
- Primary: Handle all writes (50 W/sec)
- Read replicas (x2): Handle reads (500 R/sec)
- Query routing: Write to primary, read from replica

Connection pooling:
- PgBouncer: 100 connections
- Connection per thread: 20 threads/instance × 20 instances = 400
- Reuse via pooling: Efficiently share 100 connections
```

#### Database Archive Strategy
```
Data retention:
- Active data: Last 90 days in PostgreSQL
- Archive: Older data in S3/Redshift for analytics

Archival job (nightly):
1. Identify records > 90 days old
2. Export to Parquet (compressed)
3. Upload to S3 (by month)
4. Delete from PostgreSQL

Storage reduction:
- PostgreSQL: 100 GB (90 days of data)
- S3 Archive: 1.2 TB (3+ years at 400 GB/year)
- Cost: ~$30/month S3 storage
- Benefit: Fast queries on recent data, cheap long-term retention
```

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios Table

| Failure | Detection | Recovery | RTO | Impact |
|---------|-----------|----------|-----|--------|
| **Single gate down** | 10 sec (heartbeat) | Route to nearest gate | 10 sec | Queue at one gate |
| **Floor sensor network down** | 1 min (no updates) | Use last known state | 1 min | Stale space info |
| **Redis down** | 1 sec (connection failed) | Rebuild from DB | 10 sec | Brief unavailability |
| **PostgreSQL down** | 30 sec (query timeout) | Promote read replica | 30 sec | No reservations accepted |
| **API service down** | 5 sec (LB check) | Reroute to healthy instance | 5 sec | Brief 5xx responses |
| **Payment processor down** | Immediate (failed auth) | Queue payment, collect later | 5 min | Cash/manual payment |
| **Email service down** | On send failure | Retry with backoff | 30 min | No confirmation emails |
| **Internet outage** | 1 sec (no connectivity) | Activate edge gateway local mode | Seconds | Limited to stored reservations |

### High Availability Strategy

#### Multi-Site Redundancy
```
Primary Lot (Main): 5,000 spaces
- 2 entry gates
- 2 exit gates
- PostgreSQL primary
- Redis cache
- 20 API instances

Backup Lot (Spillover): 2,000 spaces
- 1 entry gate
- 1 exit gate
- PostgreSQL read replica
- Limited API (5 instances)

If Primary lot full:
- Offer spillover at discounted rate ($2.50 vs $3.50)
- Shuttle service to main parking (optional)
- Automatic load balancing when > 90% full

If Primary lot down:
- All traffic diverted to Backup
- Reduced capacity but operational
```

#### Backup Power & Network
```
Power:
- UPS on each edge gateway: 8 hours (battery backup)
- Generator for main infrastructure: 24 hours
- Solar panels: Supplement during day

Network:
- Primary: Fiber-optic to main data center
- Backup: 4G cellular modem (failover internet)
- Local mesh network: Sensor communication (ZigBee)

Worst-case scenario:
- Internet down, power to main building fails
- Lots of vehicles in lot
- Edge gateways operate independently (local mode)
- Record entries/exits on local SSD
- Sync when connectivity restored
- Zero loss of payment data
```

---

## 9. Monitoring & Observability

### Key Metrics Table

| Metric | Type | Alert Threshold | Owner | Action |
|--------|------|-----------------|-------|--------|
| **Available spaces** | Real-time | < 200 spaces (< 5%) | Ops | Alert lot full, start spillover |
| **Occupancy rate** | Real-time | > 95% or < 60% | Ops | Adjust pricing |
| **Gate throughput** | Throughput | < 30 veh/hour per gate | Ops | Add gate capacity |
| **Payment success rate** | Quality | < 99.5% | Finance | Check processor status |
| **Payment latency p99** | Latency | > 5 seconds | Platform | Investigate processor |
| **Reservation cancellation rate** | Quality | > 5% | Product | Improve UX |
| **Double booking incidents** | Safety | > 0 | Platform | Critical alert |
| **Sensor battery low** | Maintenance | < 20% any sensor | Maintenance | Schedule replacement |
| **Gate offline duration** | Availability | > 10 minutes | Ops | Manual mode activation |
| **Revenue per hour** | Business | vs. target | Finance | Price adjustment |

---

## 10. Trade-offs & Alternatives

### Decision Summary Table

| Decision | Choice | Alternatives | Reasoning |
|----------|--------|--------------|-----------|
| **Occupancy Detection** | Magnetic loop + Video | IR sensors, ultrasonic | Magnetic: reliable, Video: enforcement |
| **Reservation Model** | Pre-booking required | First-come-first-serve | Pre-booking: predictable, less searching |
| **Pricing** | Dynamic per time-of-day | Flat rate | Dynamic: maximizes revenue, encourages off-peak use |
| **Payment Processing** | Pre-auth at entry | Pay at exit only | Pre-auth: guarantees payment, faster exit |
| **Space Allocation** | AI-optimized scoring | Nearest-only, random | AI: balances distance/price/fairness |
| **Communication** | REST + WebSocket | Only REST, Only WebSocket | REST: standard, WebSocket: real-time updates |
| **Database** | PostgreSQL | DynamoDB, MongoDB | PostgreSQL: ACID, audit trails, complex queries |
| **Cache** | Redis | Memcached, in-memory | Redis: pub/sub for real-time updates |

---

## 11. Summary

A modern parking lot management system solves the fundamental urban problem of finding available parking while maximizing revenue and improving user experience. This design manages 5,000 spaces with real-time occupancy detection, handles 25,500 daily transactions with < 500ms latency, and achieves 99.95% availability through multi-layer redundancy. By combining magnetic loop sensors, AI-driven space allocation, dynamic pricing, and integrated mobile payments, the system reduces search time from 30 minutes to < 5 minutes while generating $5.3M+ annual revenue. The architecture supports 20 concurrent transactions per second, scales horizontally to multiple lots, and maintains complete audit trails for compliance and analytics.

---

## 12. References

- [Smart Parking Systems - MIT Media Lab](https://senseable.media.mit.edu/parkwhiz/)
- [Parking Management Best Practices - APTA](https://www.apta.online/resources/)
- [IoT Sensor Networks in Smart Cities - IEEE](https://ieeexplore.ieee.org/)
- [Real-time Data Processing with Redis - RedisLabs](https://redislabs.com/ebook/)
- [PostgreSQL for Transactional Systems - Official Docs](https://www.postgresql.org/docs/)
- [Payment Processing Security - PCI DSS Standards](https://www.pcisecuritystandards.org/)
- [Smart City Technologies - Sidewalks Labs](https://www.sidewalklabs.com/)
