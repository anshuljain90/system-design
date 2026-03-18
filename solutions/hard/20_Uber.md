# System Design: Uber / Lyft (Ride-Sharing & Real-Time Dispatch)

## 1. Requirements Clarification

### Functional Requirements
- Riders request a ride with pickup and dropoff locations
- Drivers accept/reject ride requests in real-time
- Match riders to drivers based on proximity and ratings
- Show ETA (Estimated Time of Arrival) for both driver and destination
- Real-time location tracking of driver during trip
- Surge pricing during high-demand periods
- Rating and review system (riders rate drivers, vice versa)
- Payment processing and receipt generation
- Ride history and trip details
- Driver availability status (online/offline, working hours)

### Non-Functional Requirements
- **Scale**: 100M+ riders, 5M+ drivers, 1M concurrent rides globally
- **Latency**: <1s for matching algorithm, <200ms for location updates
- **Availability**: 99.99% uptime (four 9s)
- **Consistency**: Real-time location accuracy within 5-10 meters
- **Geographic Coverage**: 1000+ cities across 70+ countries
- **Geospatial Queries**: Find drivers within 2 km in <50ms
- **Scalability**: Handle 100K ride requests/min peak (NYC rush hour)

### Out of Scope
- Payment gateway implementation (assume third-party integration)
- Advanced machine learning for ETA prediction
- Insurance and compliance (assume pre-configured per region)
- Driver recruitment and training

---

## 2. Back-of-the-Envelope Estimation

### Scale
- **Concurrent Riders**: 500K online (1% of 100M DAU)
- **Concurrent Drivers**: 50K online (5% of 1M DAU)
- **Ride Requests/Minute**: 100K peak (NYC rush hour)
- **Ride Matching Requests/Sec**: 100K / 60 = ~1.7K RPS
- **Location Update Frequency**: Every 3 seconds
- **Location Updates/Sec**: 50K drivers × (1/3) = ~17K RPS

### Bandwidth
- **Location Updates**: 17K RPS × 200 bytes = 3.4 Mbps
- **Ride Requests**: 1.7K RPS × 2 KB = 3.4 Mbps
- **Rating/Payment**: 500 RPS × 5 KB = 2.5 Mbps
- **Total API**: ~10 Mbps at peak

### Storage
- **Ride History**: 10M rides/day × 5 KB = 50 GB/day
- **30-day retention**: 50 GB/day × 30 = 1.5 TB hot, 30 TB archive
- **Driver Data**: 5M drivers × 50 KB profile = 250 GB
- **Rider Data**: 100M riders × 10 KB profile = 1 TB
- **Location History**: 50K drivers × 3s updates × 24 hours = 1.4B location points/day = 280 GB/day (retain 7 days = 2 TB)

### Compute
- **Matching Service**: 1.7K RPS / 500 RPS per server = ~4 servers for matching
- **Location Service**: 17K RPS / 5K RPS per server = ~4 servers for location tracking
- **Dispatch Service**: 1.7K RPS / 100 RPS per server = ~20 servers for dispatch

---

## 3. API Design

### Rider APIs

**Request Ride**:
```
POST /api/v1/rides/request
Request:
{
  "rider_id": "rider:12345",
  "pickup_location": {
    "latitude": 40.7128,
    "longitude": -74.0060,
    "address": "Times Square, New York, NY"
  },
  "dropoff_location": {
    "latitude": 40.7580,
    "longitude": -73.9855,
    "address": "Central Park, New York, NY"
  },
  "ride_type": "uberx",  # "uberx", "uberxl", "uberblack"
  "num_passengers": 2,
  "preferences": {
    "allow_shared": false,
    "accessibility_required": false
  }
}

Response:
{
  "ride_id": "ride:uuid",
  "status": "matching",  # "matching", "driver_assigned", "driver_arrived", "in_transit", "completed"
  "estimated_wait_time_seconds": 240,  # 4 minutes
  "estimated_fare": {
    "amount": 12.50,
    "currency": "USD",
    "breakdown": {
      "base_fare": 2.50,
      "distance_fare": 7.00,
      "time_fare": 1.00,
      "surge_multiplier": 1.5
    }
  },
  "surge_multiplier": 1.5,  # High demand
  "driver_eta_to_pickup_seconds": 240
}
```

**Get Ride Status**:
```
GET /api/v1/rides/{ride_id}

Response:
{
  "ride_id": "ride:uuid",
  "rider_id": "rider:12345",
  "driver_id": "driver:67890",
  "status": "driver_arrived",
  "pickup_location": {...},
  "dropoff_location": {...},
  "driver_location": {
    "latitude": 40.7160,
    "longitude": -74.0050,
    "timestamp": "2024-03-15T10:05:30Z"
  },
  "driver_name": "John Doe",
  "driver_rating": 4.8,
  "vehicle_info": {
    "make": "Toyota",
    "model": "Prius",
    "license_plate": "ABC123",
    "color": "Gray"
  },
  "estimated_arrival_seconds": 180,
  "distance_remaining_km": 2.5,
  "estimated_fare": 12.50
}
```

### Driver APIs

**Get Available Rides**:
```
GET /api/v1/drivers/{driver_id}/available-rides

Parameters:
  latitude, longitude, radius_km

Response:
{
  "nearby_rides": [
    {
      "ride_id": "ride:uuid1",
      "pickup_location": {
        "latitude": 40.7160,
        "longitude": -74.0050
      },
      "distance_to_pickup_km": 0.8,
      "estimated_pickup_time_seconds": 60,
      "rider_rating": 4.7,
      "num_passengers": 2,
      "ride_type": "uberx"
    },
    ...
  ],
  "count": 15
}
```

**Accept Ride**:
```
POST /api/v1/drivers/{driver_id}/rides/{ride_id}/accept
Request:
{}

Response:
{
  "ride_id": "ride:uuid",
  "status": "accepted",
  "pickup_location": {...},
  "dropoff_location": {...},
  "rider_name": "Alice Smith",
  "rider_rating": 4.9,
  "message": "Arriving in 4 minutes"
}
```

**Update Driver Location**:
```
POST /api/v1/drivers/{driver_id}/location
Request:
{
  "latitude": 40.7160,
  "longitude": -74.0050,
  "speed_mph": 25,
  "heading": 45,  # degrees
  "accuracy_meters": 10,
  "timestamp": "2024-03-15T10:05:30Z"
}

Response:
{
  "status": "received",
  "timestamp": "2024-03-15T10:05:30.123Z"
}
```

### Matching & Dispatch APIs (Internal)

**Get Matching Candidates**:
```
POST /internal/v1/matching/find-drivers
Request:
{
  "ride_id": "ride:uuid",
  "pickup_location": {
    "latitude": 40.7128,
    "longitude": -74.0060
  },
  "ride_type": "uberx",
  "search_radius_km": 3,
  "max_candidates": 10
}

Response:
{
  "candidates": [
    {
      "driver_id": "driver:1",
      "distance_to_pickup_km": 0.5,
      "estimated_pickup_time_seconds": 120,
      "rating": 4.9,
      "acceptance_rate": 0.95,
      "driver_current_location": {
        "latitude": 40.7200,
        "longitude": -74.0050
      }
    },
    ...
  ],
  "total_candidates": 10,
  "search_time_ms": 45
}
```

**Request Matched Ride**:
```
POST /internal/v1/matching/request-ride
Request:
{
  "ride_id": "ride:uuid",
  "driver_id": "driver:1",
  "timeout_seconds": 30
}

Response:
{
  "status": "sent",  # "sent", "accepted", "rejected", "timeout"
  "request_id": "request:uuid"
}

# Timeout: If driver doesn't respond in 30s, move to next candidate
```

---

## 4. Data Model / Schema Design

### Database Choice
- **Real-time Location**: **Redis Geospatial Indexes** or **Elasticsearch**
- **Ride Metadata**: **DynamoDB** (high write throughput for ride creation/updates)
- **Driver/Rider Profiles**: **PostgreSQL** (relational, slower-changing data)
- **Location History**: **Time-series DB** (InfluxDB, Cassandra)
- **Surge Pricing Grid**: **Redis** (fast lookup by location)
- **Rating/Reviews**: **DynamoDB** with secondary index on driver_id

### Entity Schemas

**Driver Location (Redis Geospatial)**
```
Redis GEO command: GEOADD key longitude latitude driver_id

Structure:
key: drivers:online:{city_id}
Example: drivers:online:nyc1 (NYC)
  40.7160, -74.0050, "driver:1"
  40.7200, -73.9900, "driver:2"
  40.7300, -73.9750, "driver:3"

Query: GEORADIUS drivers:online:nyc1 -74.0060 40.7128 2 km
  Returns: [driver:1, driver:2] (within 2 km)
  Latency: O(N) where N = drivers in radius, typically <50ms

Alternative: Elasticsearch Geo Queries
  Index drivers by location, query with geo_distance filter
  Similar latency, more flexible aggregations
```

**Rides Table (DynamoDB)**
```
PK: ride_id
SK: created_at (enables time-range queries)

{
  "ride_id": "ride:uuid",
  "rider_id": "rider:12345",
  "driver_id": "driver:67890",
  "status": "completed",  # "requested", "matching", "accepted", "in_transit", "completed", "cancelled"
  "ride_type": "uberx",
  "pickup_location": {
    "latitude": 40.7128,
    "longitude": -74.0060,
    "address": "Times Square"
  },
  "dropoff_location": {
    "latitude": 40.7580,
    "longitude": -73.9855,
    "address": "Central Park"
  },
  "requested_at": "2024-03-15T10:00:00Z",
  "accepted_at": "2024-03-15T10:01:30Z",
  "started_at": "2024-03-15T10:05:00Z",
  "completed_at": "2024-03-15T10:15:30Z",
  "distance_km": 2.5,
  "duration_seconds": 930,
  "base_fare": 2.50,
  "distance_fare": 7.00,
  "time_fare": 1.00,
  "surge_multiplier": 1.5,
  "total_fare": 19.50,
  "payment_method": "credit_card",
  "rating": {
    "rider_rated_driver": 4.8,
    "driver_rated_rider": 4.9
  },
  "num_passengers": 2,
  "created_at": "2024-03-15T10:00:00Z",
  "updated_at": "2024-03-15T10:15:30Z"
}
```

**Driver Profile (PostgreSQL)**
```sql
CREATE TABLE drivers (
  driver_id VARCHAR(50) PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  phone VARCHAR(20),
  first_name VARCHAR(100),
  last_name VARCHAR(100),
  rating FLOAT DEFAULT 5.0,
  rating_count INT DEFAULT 0,
  acceptance_rate FLOAT DEFAULT 1.0,
  total_rides INT DEFAULT 0,
  vehicle_id UUID REFERENCES vehicles(vehicle_id),
  vehicle_type ENUM('economy', 'comfort', 'xl', 'black'),
  license_number VARCHAR(50),
  license_expiry DATE,
  background_check_status ENUM('pending', 'approved', 'rejected'),
  is_active BOOLEAN DEFAULT true,
  is_online BOOLEAN DEFAULT false,
  total_earnings DECIMAL(10, 2) DEFAULT 0,
  joined_at TIMESTAMP,
  created_at TIMESTAMP,
  updated_at TIMESTAMP
);

CREATE INDEX idx_drivers_rating ON drivers(rating DESC);
CREATE INDEX idx_drivers_is_active ON drivers(is_active);
CREATE INDEX idx_drivers_vehicle_type ON drivers(vehicle_type);
```

**Rider Profile (PostgreSQL)**
```sql
CREATE TABLE riders (
  rider_id VARCHAR(50) PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  phone VARCHAR(20),
  first_name VARCHAR(100),
  last_name VARCHAR(100),
  profile_photo_url VARCHAR(500),
  home_location_latitude FLOAT,
  home_location_longitude FLOAT,
  work_location_latitude FLOAT,
  work_location_longitude FLOAT,
  rating FLOAT DEFAULT 5.0,
  rating_count INT DEFAULT 0,
  total_rides INT DEFAULT 0,
  payment_method_default VARCHAR(50),
  is_active BOOLEAN DEFAULT true,
  joined_at TIMESTAMP,
  created_at TIMESTAMP,
  updated_at TIMESTAMP
);

CREATE INDEX idx_riders_rating ON riders(rating DESC);
CREATE INDEX idx_riders_total_rides ON riders(total_rides DESC);
```

**Surge Pricing Grid (Redis)**
```
Redis Hash: surge:pricing:{timestamp_hour}

Example: surge:pricing:2024031510 (hour 10 on 2024-03-15)

Grid format: Geohash-based grid cells
  Cell area: ~150m × 150m
  Key: "surge:price:hash:{geohash}"
  Value: {multiplier: 1.5, surge_level: "high", ...}

Lookup:
  1. Receive pickup location (lat, lon)
  2. Convert to geohash (6-digit = ~1.2km square)
  3. Redis GET surge:price:hash:{geohash}6
  4. If not found, try 5-digit geohash (wider area)
  5. Default to 1.0 if still no surge data

Latency: O(1) hash lookup, <5ms
```

**Rating (DynamoDB)**
```
PK: ride_id
SK: rater_type  # "rider_to_driver" or "driver_to_rider"

{
  "ride_id": "ride:uuid",
  "rater_type": "rider_to_driver",
  "rater_id": "rider:12345",
  "ratee_id": "driver:67890",
  "rating": 4.8,
  "comment": "Great driver, very professional",
  "created_at": "2024-03-15T10:20:00Z",
  "updated_at": "2024-03-15T10:20:00Z"
}

GSI: driver_id (enables: "Get all ratings for driver X")
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌───────────────────────────────────────────────────────┐
│                  Client Applications                    │
│  ┌─────────────┐  ┌─────────────┐  ┌──────────────┐   │
│  │ Rider App   │  │ Driver App  │  │ Admin Web    │   │
│  │ (iOS/Droid) │  │ (iOS/Droid) │  │ (Dashboard)  │   │
│  └─────────────┘  └─────────────┘  └──────────────┘   │
└──────────┬─────────────────────────────────────────────┘
           │
    ┌──────┴──────┬─────────────┬──────────────┐
    │             │             │              │
┌───▼──────┐ ┌────▼─────┐ ┌────▼─────┐ ┌────▼──────┐
│ API GW   │ │ WebSocket│ │ Payment  │ │Analytics  │
│ (REST)   │ │ Gateway  │ │ Gateway  │ │ Pipeline  │
└───┬──────┘ └────┬─────┘ └────┬─────┘ └────┬──────┘
    │             │            │            │
    └─────────────┼────────────┴────────────┤
                  │                         │
    ┌─────────────┼─────────────────────────┴────────┐
    │             │                                   │
┌───▼────────┐ ┌─▼──────────────┐  ┌────────────┐   │
│Ride Service │ │Location Service │  │Match/Disp │   │
│(Req/Cancel) │ │(Streaming)      │  │Service    │   │
└───┬────────┘ └─┬──────────────┘  └──────┬─────┘   │
    │            │                        │         │
    │            ├────────────────────────┤         │
    │            │                        │         │
┌───▼────────────▼────────────────────────▼──────┐  │
│           Microservices Layer                   │  │
│                                                 │  │
│  ┌─────────────┐  ┌──────────────┐             │  │
│  │Rating Svc   │  │Pricing/Surge │             │  │
│  └─────────────┘  └──────────────┘             │  │
│                                                 │  │
│  ┌─────────────┐  ┌──────────────┐             │  │
│  │ETA/Route Svc│  │Notification  │             │  │
│  └─────────────┘  └──────────────┘             │  │
│                                                 │  │
└─────────────────────────────────────────────────┘  │
    │                   │                  │         │
┌───▼───────────────────▼──────────────────▼──────┐  │
│              Data Layer (Global)                 │  │
│                                                  │  │
│  ┌──────────────┐  ┌──────────────┐            │  │
│  │Redis GEO     │  │PostgreSQL    │            │  │
│  │(Driver Loc)  │  │(Profiles)    │            │  │
│  └──────────────┘  └──────────────┘            │  │
│                                                  │  │
│  ┌──────────────┐  ┌──────────────┐            │  │
│  │DynamoDB      │  │InfluxDB      │            │  │
│  │(Rides, Rtg)  │  │(Location Hist)           │  │
│  └──────────────┘  └──────────────┘            │  │
│                                                  │  │
│  ┌──────────────┐  ┌──────────────┐            │  │
│  │Redis Cache   │  │S3 / GCS      │            │  │
│  │(Surge Grid)  │  │(Documents)   │            │  │
│  └──────────────┘  └──────────────┘            │  │
│                                                  │  │
└──────────────────────────────────────────────────┘  │
         │              │              │              │
    ┌────▼──────┐  ┌─────▼────┐  ┌────▼───────┐     │
    │Message Q  │  │Search    │  │Batch Jobs  │     │
    │(Kafka)    │  │(Elastic) │  │(Spark)     │     │
    └───────────┘  └──────────┘  └────────────┘     │
```

### Component Table

| Component | Technology | Role | Latency |
|-----------|------------|------|---------|
| **API Gateway** | Kong, Nginx | Rate limiting, routing, auth | <10ms |
| **Ride Service** | Node.js/Go | Create/cancel rides, fare calculation | <50ms |
| **Location Service** | Go/Rust | Collect driver location updates | <100ms |
| **Matching Service** | Python/Java | Find nearby drivers, rank by ETA | <500ms |
| **Dispatch Service** | Go | Send ride requests, handle timeouts | <100ms |
| **Redis GEO** | Redis Cluster | Driver spatial index, O(N) query | <50ms |
| **PostgreSQL** | Master + replicas | Driver/rider profiles, strong consistency | <20ms |
| **DynamoDB** | DynamoDB | Rides table, high write throughput | <100ms |
| **InfluxDB** | Time-series DB | Location history, usage analytics | <50ms |
| **Kafka** | Message broker | Async notifications, log streaming | <500ms |

### Core Workflow

#### Rider Requests Ride → Driver Accepts → Ride Begins

```mermaid
sequenceDiagram
    participant Rider as Rider<br/>(App)
    participant RideSvc as Ride Service
    participant PriceSvc as Pricing Service
    participant MatchSvc as Matching Service
    participant DispatchSvc as Dispatch Service
    participant Driver as Driver<br/>(App)
    participant LocationSvc as Location Service
    participant Redis as Redis GEO
    participant DynamoDB as DynamoDB

    Rider->>RideSvc: POST /rides/request<br/>(pickup, dropoff)
    RideSvc->>RideSvc: Validate locations
    RideSvc->>PriceSvc: Calculate fare + surge
    PriceSvc->>Redis: GET surge:price:hash:{geohash}
    Redis-->>PriceSvc: surge_multiplier = 1.5
    PriceSvc-->>RideSvc: fare = $12.50

    RideSvc->>DynamoDB: Create ride record<br/>(status: "matching")
    DynamoDB-->>RideSvc: ride:uuid created

    RideSvc-->>Rider: ride_id, eta_wait = 240s

    RideSvc->>MatchSvc: Find drivers for ride
    MatchSvc->>Redis: GEORADIUS<br/>drivers:online:nyc1<br/>-74.0060 40.7128<br/>2 km
    Redis-->>MatchSvc: [driver:1, driver:2, driver:3]

    par Query Driver Details
        MatchSvc->>DynamoDB: Get driver:1 stats
        MatchSvc->>DynamoDB: Get driver:2 stats
        MatchSvc->>DynamoDB: Get driver:3 stats
    end

    MatchSvc->>MatchSvc: Score candidates:<br/>distance, rating, acceptance_rate
    MatchSvc-->>DispatchSvc: Top 3: [driver:1, driver:2, driver:3]

    DispatchSvc->>DispatchSvc: Send request to driver:1<br/>timeout: 30s
    DispatchSvc->>Driver: PUSH notification<br/>"New ride available"<br/>pickup_location, fare

    Driver->>Driver: Driver views ride details
    Driver->>Driver: Driver taps "Accept"

    Driver->>DispatchSvc: POST /drivers/{id}/rides/{ride_id}/accept
    DispatchSvc->>DispatchSvc: Mark ride as "accepted"
    DispatchSvc->>DynamoDB: Update ride.driver_id = driver:1
    DispatchSvc->>DynamoDB: Update ride.status = "accepted"
    DispatchSvc->>Rider: PUSH notification<br/>"Driver accepted"<br/>driver name, rating, vehicle

    Rider->>Rider: See driver location on map

    Note over Driver, LocationSvc: Driver en route to pickup
    Driver->>LocationSvc: POST /location<br/>(lat, lon, heading)
    LocationSvc->>LocationSvc: Batch location updates (5-10 per second)
    LocationSvc->>Redis: GEOADD drivers:on_trip:ride:uuid<br/>lat lon driver:1
    LocationSvc->>InfluxDB: Write location to time-series

    Rider->>Rider: Map animates driver approaching
    Rider->>Rider: (Location pushed via WebSocket every 2s)

    Driver->>Rider: Driver arrives at pickup
    Driver->>DispatchSvc: POST /rides/{ride_id}/pickup
    DispatchSvc->>DynamoDB: Update ride.status = "in_transit"
    DispatchSvc->>Rider: PUSH "Driver arriving"

    Rider->>Driver: Rider boards vehicle
    Driver->>DispatchSvc: POST /rides/{ride_id}/start
    DispatchSvc->>DynamoDB: Update ride.started_at = now()
    DispatchSvc->>Rider: Trip in progress

    Note over Driver, Rider: Ride in progress (~10 minutes)
    par Real-time Location Streaming
        Driver->>LocationSvc: Update location every 3s
        LocationSvc->>Rider: Stream location via WebSocket
    end

    Driver->>DispatchSvc: POST /rides/{ride_id}/complete<br/>(final_location)
    DispatchSvc->>DynamoDB: Update ride.status = "completed"<br/>ride.completed_at = now()
    DispatchSvc->>DynamoDB: Update ride.distance_km, duration_seconds
    DispatchSvc->>PriceSvc: Finalize fare (actual distance)
    PriceSvc-->>DispatchSvc: final_fare = $19.50
    DispatchSvc->>DynamoDB: Update ride.total_fare
    DispatchSvc->>Rider: PUSH "Trip complete"<br/>final_fare, request rating

    Rider->>Rider: Rate driver 4.8/5
    Rider->>RideSvc: POST /ratings (ride:uuid, score, comment)
    RideSvc->>DynamoDB: Store rating
    RideSvc->>DynamoDB: Update driver.rating (aggregate)

    Driver->>Driver: Rate rider 4.9/5
    Driver->>RideSvc: POST /ratings (ride:uuid, score)
    RideSvc->>DynamoDB: Store rating
```

#### Step-by-Step Text Flow
1. **Request Creation**: Rider submits pickup/dropoff; system validates locations
2. **Pricing**: Surge pricing grid queried (Redis geohash lookup) for current multiplier
3. **Fare Estimate**: Distance-based + time-based calculation shown to rider
4. **Ride Persistence**: Ride created in DynamoDB with "matching" status
5. **Driver Search**: Matching Service queries Redis GEO index for drivers within 2 km radius
6. **Candidate Ranking**: Score drivers by distance, rating, acceptance rate
7. **Dispatch Sequence**: Top candidate receives push notification with 30s timeout
8. **Acceptance Handling**: Driver accepts → DynamoDB updated, rider notified immediately
9. **Location Streaming**: Driver's location pushed to Redis GEO (on_trip index) every 3s
10. **Rider Live Map**: WebSocket delivers location updates every 2s to rider's map
11. **Trip Completion**: Driver marks complete → final fare calculated, photos/rating requested
12. **Rating Aggregation**: Ratings stored and driver's aggregate rating recalculated (weighted moving average)

---

## 6. Deep Dive: Critical Components

### Component 1: Matching Algorithm (Assigning Riders to Drivers)

**Challenge**: Match 100K ride requests/min to optimal drivers in <1 second

**Matching Algorithm** (Multi-stage):
```
Stage 1: Spatial Filtering (Redis GEO - <50ms)
  GEORADIUS drivers:online:{city_id} -74.0060 40.7128 2 km
  Returns: List of drivers within 2 km

  Example: Find drivers within 2 km of pickup
  Time: O(N) where N = drivers in search area (usually <200)
  Result: [driver:1, driver:2, driver:5, driver:12, driver:45]

Stage 2: Eligibility Filter (<100ms)
  For each driver:
    ├─ Check ride_type matches (uberx driver → uberx request)
    ├─ Verify driver is actively accepting (not on trip)
    ├─ Check driver has not been requested 2x in last minute
    ├─ Verify license/insurance current

  Filtered: [driver:1, driver:2, driver:5] → 3 candidates

Stage 3: Scoring (ML model - <100ms)
  For each candidate, compute score:

  score = w1 * distance_score
        + w2 * rating_score
        + w3 * eta_score
        + w4 * acceptance_rate_score
        - w5 * recent_cancellation_penalty

  Where:
    distance_score = (1 / distance_km) normalized
    rating_score = driver.rating / 5.0
    eta_score = (1 / eta_minutes) normalized
    acceptance_rate_score = driver.acceptance_rate
    recent_cancellation_penalty = 0.5 if cancelled last ride

  Example weights (tuned via A/B tests):
    w1=0.4 (distance most important)
    w2=0.2 (driver quality)
    w3=0.2 (speed)
    w4=0.1 (reliability)
    w5=0.1 (discourage flaky drivers)

  Scores:
    driver:1 → 0.85
    driver:2 → 0.72
    driver:5 → 0.65

Stage 4: Selection & Ranking (<50ms)
  Top candidate: driver:1 (score 0.85)
  Secondary: driver:2 (backup if driver:1 declines)
  Tertiary: driver:5 (fallback)

Total latency: 50 + 100 + 100 + 50 = ~300ms (target: <500ms)
```

**Distance Calculation** (Haversine vs Grid):
```python
def haversine_distance(lat1, lon1, lat2, lon2):
    """Calculate distance between two coordinates"""
    from math import radians, cos, sin, asin, sqrt

    lat1, lon1, lat2, lon2 = map(radians, [lat1, lon1, lat2, lon2])
    dlat = lat2 - lat1
    dlon = lon2 - lon1
    a = sin(dlat/2)**2 + cos(lat1) * cos(lat2) * sin(dlon/2)**2
    c = 2 * asin(sqrt(a))
    r = 6371  # Radius of earth in kilometers
    return c * r

# For 200 candidates, 200 distance calculations = ~50ms CPU
# Optimized: Use Redis GEORADIUS_BYMEMBER with units=km (done server-side)
# Reduces to <10ms client-side
```

**ETA Calculation** (Segment-based):
```
Given:
  - Driver current location
  - Pickup location
  - Route network (precomputed)

Lookup:
  1. Query route service for distance/time
     (precomputed from graph DB)
  2. Map-match current driver location to nearest road
  3. Query shortest path to pickup on road graph

  Example: Driver at 40.7200, -74.0050
           Pickup at 40.7128, -74.0060
           Distance: 1.2 km
           Avg speed: 20 km/h (urban traffic model)
           ETA: 1.2 / 20 * 60 = 3.6 minutes

Factors:
  - Traffic data (historical, real-time)
  - Time of day (peak hours slower)
  - Day of week (weekday != weekend)
  - Weather (rain impacts speed)

Result: ETA 4-5 minutes with 95% confidence interval
```

**Trade-offs**:
| Approach | Pros | Cons |
|----------|------|------|
| **Nearest neighbor** | Simple, fast | Ignores rating, acceptance rate |
| **Weighted scoring** | Balances multiple factors | Complex tuning, slower |
| **ML model (Neural Net)** | Learns optimal weights | High latency, hard to explain |
| **Uber's approach** | Weighted + real-time signals | Hybrid balance |

**Recommendation**: **Weighted scoring (Stage 3) with A/B testing for weight tuning**

---

### Component 2: Real-Time Location Tracking & Geospatial Indexing

**Challenge**: Track 50K drivers with location updates every 3s = 17K RPS, enable <50ms spatial queries

**Location Update Pipeline**:
```
Driver App
  │ (Every 3 seconds, iOS/Android location API)
  ├─ Collect: latitude, longitude, heading, speed, accuracy
  ├─ Compress: Remove redundant data (haven't moved >10m)
  ├─ Batch: Collect 3-5 updates before sending (reduce RPS)
  │
┌─▼──────────────────────────────────────────┐
│      Location Service (Stateless, 4 nodes) │
│  Endpoint: /drivers/{id}/location          │
│  Throughput: ~5K RPS per node × 4 = 20K   │
│                                             │
│  1. Validate location (check sanity)       │
│  2. Batch write to Redis GEO               │
│  3. Publish to Kafka for persistence       │
│  4. (Optional) Route to ETA calculator     │
│  5. Return HTTP 200                        │
│                                             │
│  Latency: <100ms (goal)                    │
└─┬──────────────────────────────────────────┘
  │
  ├─────────────────────────────┬────────────────────┐
  │                             │                    │
┌─▼────────────────┐ ┌──────────▼─────┐ ┌───────────▼──┐
│ Redis GEO Index  │ │ Kafka Topic:   │ │ InfluxDB:    │
│ (Real-time)      │ │ location_updates│ │ location_hist
│                  │ │ (Durable)      │ │ (Analytics) │
│ drivers:         │ │                │ │             │
│ online:nyc1      │ │ Retention: 7d  │ │ Retention:  │
│ on_trip:ride:uuid│ │ Replication: 3x│ │ 30 days     │
│                  │ │                │ │             │
└─┬────────────────┘ └────────────────┘ └─────────────┘
  │
  └─────── Matching Service queries ─────────>
          GEORADIUS drivers:online:nyc1
          Returns drivers within 2 km
          Latency: <50ms
```

**Geospatial Index Options**:

1. **Redis GEO** (Sorted Set with geohash):
```
Redis GEOADD drivers:online:nyc1 -74.0050 40.7200 driver:1

Internally stored as:
  Sorted Set: {geohash: driver_id}
  Geohash: Converts (lat, lon) to 52-bit integer
  Query: GEORADIUS returns drivers within radius

  Advantages:
    - O(N) where N = drivers in radius (not all drivers)
    - <50ms for 10K drivers in large city
    - Built-in, no separate service
    - Sorted Set range queries fast

  Disadvantages:
    - Geohash precision can miss close drivers (~5m error)
    - No complex filter (on Redis side)
    - Single-threaded (bottleneck at massive scale)
```

2. **Elasticsearch GEO_DISTANCE**:
```
Mapping:
  "driver_location": {
    "type": "geo_point"
  }

Query:
  GET /drivers/_search
  {
    "query": {
      "bool": {
        "filter": {
          "geo_distance": {
            "distance": "2km",
            "driver_location": {
              "lat": 40.7128,
              "lon": -74.0060
            }
          }
        }
      }
    }
  }

Advantages:
  - More complex filters (status, ride_type)
  - Aggregations (count drivers by rating)
  - Full-text search on driver attributes
  - Distributed (cluster scales)

Disadvantages:
  - Slower than Redis (100ms vs 50ms)
  - Requires separate infrastructure
  - Higher memory per record
```

**Recommendation**: **Redis GEO for real-time matching (low latency), Elasticsearch for analytics/filtering**

---

### Component 3: Surge Pricing Grid & Dynamic Pricing

**Challenge**: Compute surge multiplier for every location in city, update every minute based on demand

**Surge Pricing Algorithm**:
```
Demand Formula:
  demand_ratio = (requests_in_last_5_min) / (available_drivers_in_area)

  Example NYC:
    Total requests: 1000
    Available drivers: 500
    demand_ratio = 1000 / 500 = 2.0 (2 requests per driver)

Surge Multiplier:
  if demand_ratio < 1.0:
    multiplier = 1.0  # Oversupply, no surge
  elif demand_ratio < 1.5:
    multiplier = 1.0 + 0.2 * (demand_ratio - 1.0) = 1.1
  elif demand_ratio < 2.0:
    multiplier = 1.2 + 0.3 * (demand_ratio - 1.5) = 1.35
  elif demand_ratio < 3.0:
    multiplier = 1.5 + 0.4 * (demand_ratio - 2.0) = 1.9
  else:
    multiplier = min(2.5 + 0.2 * (demand_ratio - 3.0), 4.0)  # Cap at 4x

Example scaling:
  demand_ratio = 0.8 → multiplier = 1.0
  demand_ratio = 1.2 → multiplier = 1.04
  demand_ratio = 1.8 → multiplier = 1.32
  demand_ratio = 2.5 → multiplier = 1.7
  demand_ratio = 4.0 → multiplier = 2.9
```

**Geohash-Based Grid**:
```
Precision Levels:
  Precision 4: ~39 km × 19 km (too coarse)
  Precision 5: ~9.7 km × 4.9 km (city-level)
  Precision 6: ~2.4 km × 1.2 km (neighborhood) ← USE THIS
  Precision 7: ~600 m × 300 m (very fine)

For NYC (Manhattan ~13 km × 2 km):
  Use precision 6: ~10 geohashes cover entire Manhattan
  Update interval: 1 minute

Example geohash: "dr5re" (Manhattan, 6 chars)
  Covers ~2.4 km × 1.2 km area
  All pickups in this geohash use same surge_multiplier

Redis structure:
  Key: surge:price:dr5re
  Value: {
    "multiplier": 1.5,
    "demand_ratio": 2.1,
    "timestamp": "2024-03-15T10:05:00Z",
    "surge_level": "high"  # "low", "normal", "high", "extreme"
  }

Query (at 10ms latency):
  1. Convert pickup (lat, lon) to geohash(precision=6)
  2. Redis GET surge:price:{geohash}
  3. Extract multiplier from response
```

**Update Process** (Every 1 minute):
```
1. Batch Job (Spark):
   Aggregate metrics from last 5 minutes:
   - Request count per geohash
   - Available driver count per geohash
   - Calculate demand_ratio
   - Compute surge_multiplier

2. Write to Redis:
   For each geohash in city:
     SET surge:price:{geohash} {multiplier, demand_ratio}
     EXPIRE in 2 minutes (safety fallback)

3. Timing:
   Batch runs at :00, :01, :02, ... (every minute)
   Updates propagate within 30 seconds

4. Edge Case - Extreme Demand:
   If demand_ratio > 3.0:
     Alert dispatch team
     May enable surge notifications
     Consider incentivizing driver login
```

**Trade-offs**:
| Approach | Pros | Cons |
|----------|------|------|
| **Static pricing** | Simple, predictable | Doesn't reflect demand, loss of revenue |
| **Geohash grid surge** | Fast lookup, granular | Geohash precision trade-off |
| **Real-time formula** | Most accurate | Complex, harder to debug |
| **Uber's approach** | Geohash grid updated every minute | Good balance |

**Recommendation**: **Geohash precision 6 with 1-minute updates**

---

## 7. Scalability & Performance

### Scaling Per Layer

#### Matching Service
- **Throughput**: 1.7K ride requests/sec
- **Per server**: 500 RPS
- **Needed**: 4 servers (redundancy: 5)
- **Hardware**: c5.xlarge (4 vCPU, 8 GB)

#### Location Service
- **Throughput**: 17K location updates/sec
- **Per server**: 5K RPS
- **Needed**: 4 servers
- **Hardware**: c5.xlarge

#### Redis GEO Cluster
- **Data per driver**: ~200 bytes (geohash, metadata)
- **50K drivers**: 10 MB
- **Memory per shard**: ~1 GB (with replication)
- **Cluster size**: 3 shards × 3 replicas = 9 nodes

#### PostgreSQL Databases
- **Profiles**: 100M riders + 5M drivers = ~1.5 TB data
- **Throughput**: ~10K RPS (mostly reads)
- **Config**: Primary + 5 read replicas (c5.4xlarge each)

#### DynamoDB
- **Write throughput**: 1K rides/min = ~17 RPS (provisioned: 100 RPS for margin)
- **Read throughput**: ~5K RPS (queries, auto-scaling)
- **On-demand mode** may be more cost-effective here

### Sharding Strategy

**Redis GEO by City**:
```
Redis instances per city:
  drivers:online:nyc1, drivers:online:la1, drivers:online:sf1
  Each city's drivers sharded to separate Redis instance

  No cross-city queries needed (matching is local)
  Easy to scale: add new city → add new Redis instance
```

**DynamoDB Rides Table**:
```
Automatic partitioning by DynamoDB:
  PK: ride_id (UUID, distributed hashing)

  DynamoDB internally manages sharding
  - Partitions grow/shrink automatically
  - Hot partitions auto-split if overloaded

  Query patterns supported:
    - Get ride by ride_id (direct lookup)
    - Query rides by user_id (GSI)
    - Query rides by driver_id (GSI)
```

### Performance Optimizations

1. **Connection Pooling**:
   - PostgreSQL: PgBouncer (1000 app connections → 100 DB connections)
   - Redis: Connection pool with 50 concurrent connections

2. **Caching**:
   - Driver/rider profile in Redis (TTL: 1 hour)
   - Eliminates PostgreSQL queries for repeated profile lookups

3. **Batch Location Updates**:
   - Driver app batches 3-5 location updates, sends every 10 seconds
   - Reduces RPS from 17K to ~1.7K (10x reduction)
   - Acceptable latency trade-off (1-3 second delay)

4. **Asynchronous Notifications**:
   - Don't send notification in critical path
   - Queue to Kafka, process asynchronously
   - Reduces ride request latency by 200ms

5. **Geohash Pre-calculation**:
   - Pre-compute geohashes for all common locations
   - Cache in Redis Strings (fastest lookup)

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios

| Failure | Impact | Detection | Mitigation |
|---------|--------|-----------|-----------|
| **Matching service dies** | New rides can't be matched for 1-2 min | Service unhealthy | Auto-failover to backup, queue rides in Kafka |
| **Redis GEO down** | Can't find drivers spatially | Redis connection timeout | Fallback to PostgreSQL geospatial query (slower) |
| **Driver location stream backlog** | Stale locations for 5-10 min | Kafka lag >1M messages | Increase consumer parallelism, alert team |
| **PostgreSQL replica lag** | Driver profiles may be inconsistent | Replication lag >5s | Read from primary temporarily |
| **Ride creation fails** | Rider sees error, can retry | HTTP 500 response | Idempotent ride_id, deduplication |
| **Payment fails** | Ride completes but charge fails | Payment service timeout | Queue charge for retry, notify rider |
| **City-level outage** | All rides in that city fail | All services down | Reroute to nearest region (cross-region) |

### Durability & Availability

**Replication**:
- **DynamoDB**: 3x within region, cross-region backup
- **PostgreSQL**: Synchronous replication to standby (RPO = 0)
- **Redis**: Async replication 3 nodes
- **Kafka**: Replication factor 3

**Idempotency**:
```python
# Ride creation idempotency
@app.post("/rides/request")
def create_ride(request_body):
    # Idempotency key: derived from rider + timestamps
    idempotency_key = hash(f"{rider_id}:{pickup_id}:{timestamp_hour}")

    # Check if already created
    existing_ride = get_cached_ride(idempotency_key)
    if existing_ride:
        return existing_ride  # Deduplication

    # Create new ride
    ride = Ride(...)
    db.save(ride)
    cache.set(idempotency_key, ride, ttl=3600)

    return ride

# Benefit: Rider can retry without creating duplicate rides
```

**Circuit Breaker** (for Redis GEO):
```python
class RedisCircuitBreaker:
    def __init__(self):
        self.failures = 0
        self.state = "CLOSED"

    def query_drivers(self, lat, lon, radius_km):
        if self.state == "OPEN":
            return self.fallback_postgres_query(lat, lon, radius_km)

        try:
            return redis.georadius(lat, lon, radius_km)
        except RedisConnectionError:
            self.failures += 1
            if self.failures > 5:
                self.state = "OPEN"
            raise
```

---

## 9. Monitoring & Observability

### Key Metrics

| Metric | Target | Collection |
|--------|--------|-----------|
| **Matching** | | |
| Match Success Rate | >99% | Ride status tracking |
| Match Latency p99 | <500ms | Service logs |
| Avg Drivers per Request | >3 | Analytics |
| **Location** | | |
| Location Update Latency | <100ms | Service metrics |
| Location Accuracy | ±10m | GPS data quality |
| Concurrent Drivers | Monitor | Real-time count |
| **Pricing** | | |
| Avg Surge Multiplier | 1.0-2.0 | Pricing logs |
| Revenue per Ride | Monitor | Payment logs |
| **Reliability** | | |
| Ride Completion Rate | >98% | Ride status |
| Driver Cancellation Rate | <5% | Ride analytics |
| System Uptime | >99.99% | Availability monitoring |

### Logging & Tracing

**Ride Lifecycle Log**:
```json
{
  "ride_id": "ride:uuid",
  "rider_id": "rider:12345",
  "timeline": [
    {
      "event": "ride_requested",
      "timestamp": "2024-03-15T10:00:00Z",
      "pickup_location": [40.7128, -74.0060],
      "estimated_fare": 12.50
    },
    {
      "event": "matching_started",
      "timestamp": "2024-03-15T10:00:01Z",
      "search_radius_km": 2
    },
    {
      "event": "driver_matched",
      "timestamp": "2024-03-15T10:00:05Z",
      "driver_id": "driver:1",
      "driver_eta_seconds": 240,
      "match_score": 0.85
    },
    {
      "event": "driver_accepted",
      "timestamp": "2024-03-15T10:00:08Z",
      "driver_id": "driver:1"
    },
    {
      "event": "driver_arrived",
      "timestamp": "2024-03-15T10:04:30Z",
      "arrival_latitude": 40.7160,
      "arrival_longitude": -74.0050
    },
    {
      "event": "trip_started",
      "timestamp": "2024-03-15T10:05:00Z"
    },
    {
      "event": "trip_completed",
      "timestamp": "2024-03-15T10:15:30Z",
      "final_location": [40.7580, -73.9855],
      "distance_km": 2.5,
      "duration_minutes": 10,
      "final_fare": 19.50
    }
  ]
}
```

---

## 10. Trade-offs & Alternatives

### Decision Table

| Decision | Chosen | Alternatives | Reason |
|----------|--------|--------------|--------|
| **Location Index** | Redis GEO | Elasticsearch, PostGIS | Redis <50ms, Elasticsearch 100ms |
| **Location Update Interval** | 3 seconds | 1 sec (real-time), 10 sec (batch) | 3s balances latency + bandwidth |
| **Matching Latency** | <500ms | <100ms (aggressive), 1s (relaxed) | 500ms good UX without overload |
| **Surge Pricing** | Geohash every minute | Real-time algorithm, hourly | 1-min granular but tractable |
| **Ride Persistence** | DynamoDB | PostgreSQL, MongoDB | DynamoDB scales writes, low cost |
| **Driver Profiles** | PostgreSQL | NoSQL | Relational data, complex queries |
| **Location History** | InfluxDB time-series | Cassandra, DynamoDB | InfluxDB optimized for time-series |
| **Matching Algorithm** | Weighted scoring | ML model, simple nearest | Weighted: fast, explainable, A/B testable |

### Trade-off Analysis

#### Matching Latency vs Accuracy
```
Fast Matching (300ms):
  ✓ Responsive UX
  ✓ Driver accepts quickly
  ✗ May select suboptimal driver (farther away)

Thorough Matching (1s):
  ✓ Query all drivers, pick best
  ✓ Lower ETA
  ✗ Feels slow to rider

Uber's Approach: 500ms
  - Query nearby drivers (500ms)
  - Score top 3 candidates
  - Good balance UX + quality
```

#### Location Update Frequency vs Bandwidth
```
Every second (Real-time):
  ✓ Most accurate location
  ✗ 17K RPS × 200 bytes = 3.4 Mbps × 50K drivers = unscalable

Every 10 seconds (Batch):
  ✓ Low bandwidth
  ✗ 10s stale location (driver moves 50m+)

Every 3 seconds (Uber's default):
  ✓ ~5m location error acceptable
  ✓ Bandwidth manageable
  ✓ Can be adaptive (increase frequency in high-traffic)
```

---

## 11. Summary

Uber is a ride-sharing platform matching 500K concurrent riders with 50K concurrent drivers globally. The architecture uses Redis Geospatial indexes for fast driver discovery (<50ms), enabling matching of 100K+ ride requests/min to nearby drivers in <500ms. Weighted scoring algorithm ranks drivers by distance, rating, and ETA; DynamoDB stores rides with high write throughput; PostgreSQL maintains driver/rider profiles with read replicas. Dynamic surge pricing uses a geohash grid updated every minute; location updates streamed every 3 seconds to balance latency and bandwidth. Real-time location tracking via Redis enables live map updates to riders; Kafka persists location history for replay and analytics. Reliability is achieved through Redis circuit breakers (fallback to PostgreSQL geospatial queries), multi-region deployment, and idempotent ride creation. The system scales horizontally per city with dedicated Redis instances and supports 99.99% availability through cross-region failover.

---

## 12. References

1. **Geospatial Indexing**: [Redis Geospatial Commands](https://redis.io/commands#geo) — Efficient spatial queries
2. **PostgreSQL PostGIS**: [PostGIS Documentation](https://postgis.net/) — Alternative geospatial approach
3. **Haversine Formula**: [Calculating Distance Between Two Coordinates](https://en.wikipedia.org/wiki/Haversine_formula) — Distance metrics
4. **Geohashing**: [Geohash Wikipedia](https://en.wikipedia.org/wiki/Geohash) — Grid-based geospatial encoding
5. **Uber Engineering**: [Scaling Uber's Real-Time Infrastructure](https://engineering.uber.com/) — Platform insights
6. **Lyft Engineering**: [Lyft Dispatch Architecture](https://eng.lyft.com/) — Matching and dispatch patterns
7. **DynamoDB Design Patterns**: [Designing DynamoDB Tables](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/) — Scalable data storage
8. **Distributed Systems**: [Designing Data-Intensive Applications](https://dataintensive.fund/) — Fault tolerance, consistency patterns
