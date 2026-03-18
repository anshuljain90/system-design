# System Design: Food Delivery App (DoorDash / Uber Eats)

## 1. Requirements Clarification

### Functional Requirements
1. **Customer journey** — Browse restaurants, view menus, place orders, track delivery in real-time
2. **Order management** — Create orders, accept/confirm, assign drivers, manage status
3. **Driver matching** — Find available drivers, assign closest/best driver, optimize routes
4. **Real-time tracking** — Show customer driver location on map, ETA updates
5. **Restaurant management** — Manage menu, receive orders, mark items as ready
6. **Payment** — Process payments, handle refunds, support multiple payment methods
7. **Rating & reviews** — Rate restaurants and drivers, write reviews
8. **Promotions** — Discount codes, surge pricing, dynamic pricing

### Non-Functional Requirements
1. **Latency** — Order placement: < 500ms; Real-time updates: < 2s; Search: < 200ms
2. **Scale** — 50M DAU, 10K orders/minute peak, 500K active drivers
3. **Availability** — 99.99% uptime for order placement; 99.9% for real-time tracking
4. **Consistency** — Strong consistency for payments; eventual consistency for reviews/tracking
5. **Freshness** — Driver locations update every 5-10 seconds

### Out of Scope
- In-app messaging between customers and drivers (separate system)
- Detailed customer financial history (separate finance system)
- Seller analytics dashboard (separate BI system)
- Fraud detection (separate ML system, though mentioned)

---

## 2. Back-of-the-Envelope Estimation

### Traffic
- **DAU**: 50M users
- **Active orders**: 50M DAU × 0.3 orders/day ≈ **15M orders/day**
- **Peak RPS**: 15M orders ÷ 86400 sec × peak factor 8 ≈ **1,400 RPS order creation**
- **Location updates**: 500K drivers × 1 update/10s ≈ **50K location RPS**
- **Real-time tracking**: 5M concurrent orders × 0.5 updates/sec ≈ **2.5M WebSocket connections**
- **Search queries**: 20M DAU searching × 5 searches/session ≈ **1,200 RPS**

### Storage Estimation
- **Orders**: 15M/day × 365 days × 5 years × 2 KB ≈ **55 TB** (retention: 5 years for legal)
- **Order items**: 15M orders × 4 items avg × 500 bytes ≈ **30 TB**
- **Driver locations**: 500K drivers × 100 bytes × hourly snapshots × 24 × 30 ≈ **360 GB/month**
  - Retention: 30 days ≈ **12 TB**
- **Restaurants**: 1M restaurants × 10 KB ≈ **10 TB**
- **Menus**: 1M restaurants × 100 items × 1 KB ≈ **100 GB**
- **Payment records**: 15M orders × 500 bytes ≈ **7.5 TB**
- **Total**: ~100 TB hot (current year); ~500 TB cold (archived)

### Bandwidth
- **Order placement**: 1,400 RPS × 5 KB ≈ **7 MB/s**
- **Location updates**: 50K RPS × 200 bytes ≈ **10 MB/s**
- **Real-time tracking**: 2.5M WebSocket × 100 bytes/sec ≈ **250 MB/s**
- **Menu browsing**: 1,200 RPS × 50 KB ≈ **60 MB/s**
- **Total peak**: ~330 MB/s

### Cache Strategy
- **Restaurant listings**: Top 1K restaurants × 10 KB ≈ **10 MB** → Redis
- **Menu cache**: Top 100K restaurants × 50 KB ≈ **5 GB** → Redis Cluster
- **Order state**: 5M concurrent orders × 100 bytes ≈ **500 MB** → Redis
- **Driver locations**: 500K drivers × 100 bytes ≈ **50 MB** → Redis Sorted Set (for geo-spatial queries)

---

## 3. API Design

### REST Endpoints

```
# CUSTOMER API

GET /api/v1/restaurants/search
  Query params:
    - latitude (float)
    - longitude (float)
    - radius (int, default=2000)
    - category (string, optional): "fast_food", "pizza", "asian"
    - min_rating (float, optional)
    - sort (string): "distance", "rating", "delivery_time"
    - limit (int, default=20)

  Response 200:
  {
    "status": "success",
    "data": {
      "restaurants": [
        {
          "id": "rst_123",
          "name": "Pizza Palace",
          "latitude": 40.7128,
          "longitude": -74.0060,
          "rating": 4.5,
          "review_count": 2050,
          "delivery_fee": 2.99,
          "estimated_delivery_min": 25,
          "is_open": true,
          "tags": ["Pizza", "Italian"],
          "logo_url": "..."
        }
      ],
      "total_count": 150
    }
  }

GET /api/v1/restaurants/{restaurant_id}/menu
  Response 200:
  {
    "status": "success",
    "data": {
      "restaurant": {
        "id": "rst_123",
        "name": "Pizza Palace"
      },
      "categories": [
        {
          "name": "Pizzas",
          "items": [
            {
              "id": "item_1001",
              "name": "Margherita",
              "price": 12.99,
              "description": "...",
              "available": true,
              "tags": ["vegetarian"]
            }
          ]
        }
      ]
    }
  }

POST /api/v1/orders
  Body:
  {
    "restaurant_id": "rst_123",
    "customer_id": "cust_456",
    "delivery_address": {
      "latitude": 40.7100,
      "longitude": -74.0080,
      "address": "456 Main St"
    },
    "items": [
      {
        "item_id": "item_1001",
        "quantity": 2,
        "special_instructions": "extra cheese"
      }
    ],
    "payment_method_id": "pm_789",
    "promo_code": "SAVE10"
  }

  Response 201:
  {
    "status": "success",
    "data": {
      "order_id": "ord_999",
      "total_amount": 31.47,
      "estimated_delivery_time": "2024-03-17T10:45:00Z",
      "status": "confirmed"
    }
  }

GET /api/v1/orders/{order_id}
  Response 200:
  {
    "status": "success",
    "data": {
      "order_id": "ord_999",
      "status": "with_driver",
      "restaurant": {...},
      "customer": {...},
      "items": [...],
      "subtotal": 27.98,
      "delivery_fee": 2.99,
      "tax": 2.50,
      "total": 33.47,
      "timeline": [
        {"status": "confirmed", "timestamp": "2024-03-17T10:15:00Z"},
        {"status": "preparing", "timestamp": "2024-03-17T10:18:00Z"},
        {"status": "ready_for_pickup", "timestamp": "2024-03-17T10:32:00Z"},
        {"status": "picked_up", "timestamp": "2024-03-17T10:35:00Z"}
      ],
      "driver": {
        "id": "drv_111",
        "name": "John",
        "rating": 4.8,
        "vehicle": "Honda Civic",
        "license_plate": "ABC123",
        "current_location": {"latitude": 40.7150, "longitude": -74.0090},
        "eta_minutes": 8
      }
    }
  }

# WEBSOCKET for Real-time Tracking

WS /api/v1/ws/track/{order_id}
  Message (outgoing every 2-5 seconds):
  {
    "type": "location_update",
    "order_id": "ord_999",
    "driver": {
      "location": {"latitude": 40.7150, "longitude": -74.0090},
      "eta_seconds": 420
    }
  }

# RESTAURANT API

POST /api/v1/restaurants/{restaurant_id}/orders/{order_id}/accept
  Response 200: {"status": "accepted", "estimated_prep_time": 20}

POST /api/v1/restaurants/{restaurant_id}/orders/{order_id}/ready
  Response 200: {"status": "ready_for_pickup"}

# DRIVER API

GET /api/v1/drivers/{driver_id}/available_orders
  Query params:
    - latitude (float)
    - longitude (float)
    - radius (int, default=5000)

  Response 200:
  {
    "status": "success",
    "data": {
      "orders": [
        {
          "order_id": "ord_999",
          "restaurant": {...},
          "customer": {...},
          "pickup_location": {...},
          "dropoff_location": {...},
          "estimated_delivery_distance": 3.2,
          "estimated_commission": 4.50,
          "surge_multiplier": 1.2
        }
      ]
    }
  }

POST /api/v1/drivers/{driver_id}/accept_order/{order_id}
  Response 200: {"status": "accepted", "eta_to_restaurant": 5}

PUT /api/v1/drivers/{driver_id}/location
  Body: {"latitude": 40.7150, "longitude": -74.0090}
  Response 200: {"status": "updated"}
```

---

## 4. Data Model / Schema Design

### Database Choice
**Primary**: PostgreSQL + Timescale DB (time-series extension) for location history
**Secondary**:
- **Redis**: Order cache, driver locations (sorted set for geo-queries), real-time state
- **MongoDB**: Menu items (flexible schema), restaurant data
- **Cassandra**: Time-series location history (high write throughput)
- **S3**: Photos, receipts

### Core Schema

```sql
-- Restaurants Table
CREATE TABLE restaurants (
  id BIGSERIAL PRIMARY KEY,
  external_id VARCHAR(64) UNIQUE,
  name VARCHAR(255) NOT NULL,
  description TEXT,
  latitude DECIMAL(10, 8) NOT NULL,
  longitude DECIMAL(11, 8) NOT NULL,
  address VARCHAR(500),
  phone VARCHAR(20),
  delivery_fee DECIMAL(5, 2),
  min_order_amount DECIMAL(8, 2),
  avg_delivery_time_minutes INT,
  rating DECIMAL(3, 2),
  review_count INT DEFAULT 0,
  is_open BOOLEAN,
  owner_id BIGINT REFERENCES users(id),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP,
  INDEX idx_location USING GIST (
    geography(ST_Point(longitude, latitude))
  ),
  INDEX idx_open (is_open),
  FULLTEXT INDEX idx_name (name)
);

-- Menu Items Table
CREATE TABLE menu_items (
  id BIGSERIAL PRIMARY KEY,
  restaurant_id BIGINT NOT NULL REFERENCES restaurants(id),
  name VARCHAR(255) NOT NULL,
  description TEXT,
  price DECIMAL(8, 2) NOT NULL,
  category VARCHAR(100),
  is_available BOOLEAN DEFAULT TRUE,
  photo_url VARCHAR(500),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP,
  INDEX idx_restaurant (restaurant_id),
  INDEX idx_available (restaurant_id, is_available)
);

-- Orders Table
CREATE TABLE orders (
  id BIGSERIAL PRIMARY KEY,
  external_id VARCHAR(64) UNIQUE,
  customer_id BIGINT NOT NULL REFERENCES users(id),
  restaurant_id BIGINT NOT NULL REFERENCES restaurants(id),
  driver_id BIGINT REFERENCES users(id),
  status VARCHAR(50),  -- pending, confirmed, preparing, ready, picked_up, in_delivery, completed, cancelled
  subtotal DECIMAL(10, 2),
  delivery_fee DECIMAL(8, 2),
  tax DECIMAL(10, 2),
  total DECIMAL(10, 2),
  promo_code_applied VARCHAR(100),
  discount_amount DECIMAL(10, 2),
  delivery_address JSONB,  -- {address, latitude, longitude}
  payment_method_id VARCHAR(100),
  payment_status VARCHAR(50),  -- pending, authorized, captured, failed, refunded
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  confirmed_at TIMESTAMP,
  picked_up_at TIMESTAMP,
  delivered_at TIMESTAMP,
  INDEX idx_customer (customer_id),
  INDEX idx_restaurant (restaurant_id),
  INDEX idx_driver (driver_id),
  INDEX idx_status (status),
  INDEX idx_created_at (created_at),
  INDEX idx_payment_status (payment_status)
);

-- Order Items Table
CREATE TABLE order_items (
  id BIGSERIAL PRIMARY KEY,
  order_id BIGINT NOT NULL REFERENCES orders(id),
  menu_item_id BIGINT NOT NULL REFERENCES menu_items(id),
  quantity INT NOT NULL,
  price DECIMAL(8, 2),  -- price at time of order
  special_instructions TEXT,
  INDEX idx_order (order_id)
);

-- Driver Locations (Time-series)
CREATE TABLE driver_locations (
  time TIMESTAMP NOT NULL,
  driver_id BIGINT NOT NULL,
  latitude DECIMAL(10, 8),
  longitude DECIMAL(11, 8),
  order_id BIGINT,
  accuracy_meters INT,
  PRIMARY KEY (driver_id, time)
) PARTITION BY RANGE (time);

-- Order Status Timeline
CREATE TABLE order_status_timeline (
  id BIGSERIAL PRIMARY KEY,
  order_id BIGINT NOT NULL REFERENCES orders(id),
  status VARCHAR(50),
  changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  changed_by VARCHAR(50),  -- system, customer, driver, restaurant
  INDEX idx_order (order_id),
  INDEX idx_changed_at (changed_at)
);

-- Driver Table
CREATE TABLE drivers (
  id BIGSERIAL PRIMARY KEY,
  user_id BIGINT UNIQUE REFERENCES users(id),
  vehicle_type VARCHAR(50),  -- car, bike, scooter
  license_plate VARCHAR(20),
  current_status VARCHAR(50),  -- offline, online, on_delivery
  current_latitude DECIMAL(10, 8),
  current_longitude DECIMAL(11, 8),
  acceptance_rate DECIMAL(3, 2),
  cancellation_rate DECIMAL(3, 2),
  rating DECIMAL(3, 2),
  total_deliveries INT DEFAULT 0,
  is_verified BOOLEAN,
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  INDEX idx_current_location USING GIST (
    geography(ST_Point(current_longitude, current_latitude))
  ),
  INDEX idx_status (current_status)
);

-- Ratings Table
CREATE TABLE ratings (
  id BIGSERIAL PRIMARY KEY,
  order_id BIGINT NOT NULL REFERENCES orders(id),
  rater_type VARCHAR(20),  -- customer_on_driver, customer_on_restaurant
  rater_id BIGINT NOT NULL REFERENCES users(id),
  rated_entity_id BIGINT,  -- driver_id or restaurant_id
  rating INT CHECK (rating >= 1 AND rating <= 5),
  review_text TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  INDEX idx_order (order_id),
  INDEX idx_rated_entity (rated_entity_id)
);

-- Payments Table
CREATE TABLE payments (
  id BIGSERIAL PRIMARY KEY,
  order_id BIGINT UNIQUE NOT NULL REFERENCES orders(id),
  payment_method_id VARCHAR(100),
  amount DECIMAL(10, 2),
  currency VARCHAR(3) DEFAULT 'USD',
  status VARCHAR(50),  -- pending, authorized, captured, failed, refunded
  transaction_id VARCHAR(100),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  processed_at TIMESTAMP,
  INDEX idx_order (order_id),
  INDEX idx_status (status)
);

-- Promo Codes
CREATE TABLE promo_codes (
  id BIGSERIAL PRIMARY KEY,
  code VARCHAR(50) UNIQUE,
  discount_type VARCHAR(20),  -- percentage, fixed_amount
  discount_value DECIMAL(10, 2),
  max_discount DECIMAL(10, 2),
  min_order_amount DECIMAL(10, 2),
  usage_limit INT,
  usage_count INT DEFAULT 0,
  valid_from TIMESTAMP,
  valid_until TIMESTAMP,
  active BOOLEAN DEFAULT TRUE,
  INDEX idx_code (code),
  INDEX idx_valid (active, valid_from, valid_until)
);
```

---

## 5. High-Level Design

### Architecture Diagram

```
┌────────────────────────────────────────────────────────────────┐
│                         Client Layer                           │
│    Customer App / Restaurant App / Driver App / Web Browser    │
└─────────────────────────────┬────────────────────────────────┘
                              │
                ┌─────────────┴──────────────┐
                │                            │
        ┌───────▼────────┐          ┌────────▼────────┐
        │  CDN/WAF       │          │  WebSocket      │
        │ (CloudFlare)   │          │  Gateway (Nginx)│
        └───────┬────────┘          └────────┬────────┘
                │                            │
                │        ┌───────────────────┤
                │        │                   │
        ┌───────▼────────▼──┐      ┌─────────▼──────────┐
        │   Load Balancer   │      │ Real-time Pub/Sub  │
        │   (AWS ALB)       │      │ (Kafka / Redis)    │
        └────────┬──────────┘      └─────────┬──────────┘
                 │                            │
    ┌────────────┼────────────┬───────────────┘
    │            │            │
┌───▼───┐ ┌─────▼────┐ ┌─────▼─────┐
│ API   │ │  Driver  │ │ Real-time │
│Server │ │Matching  │ │  Service  │
│  (Go) │ │ Service  │ │ (WebSocket)
└───┬───┘ └─────┬────┘ └─────┬─────┘
    │           │            │
    │    ┌──────┴────────┐   │
    │    │               │   │
┌───▼────▼───┬──────────▼──┬▼────────────┬──────────┐
│PostgreSQL  │ MongoDB    │ Redis       │Cassandra │
│(Orders,    │(Menu,      │ (Real-time  │(Location │
│Payments)   │Restaurants)│ Cache)      │History)  │
└────────────┴────────────┴─────────────┴──────────┘
    │                           │
    │                           │
┌───▼───────────────────────────▼─────────┐
│  Background Services / Workers           │
│ - Order processing (payment, status)    │
│ - Driver matching (ML-based)            │
│ - ETA calculation (map service)         │
│ - Notification service (Kafka)          │
└─────────────────────────────────────────┘
```

### Component Table

| Component | Technology | Responsibility |
|-----------|-----------|-----------------|
| **API Gateway** | Kong / AWS ALB | Rate limiting, routing, auth |
| **Load Balancer** | HAProxy / AWS ALB | Distribute traffic |
| **API Server** | Go / Python (FastAPI) | REST endpoints, business logic |
| **WebSocket Gateway** | Nginx + Node.js | Real-time tracking connections |
| **Driver Matching** | Go service | Match drivers to orders (geo-spatial) |
| **PostgreSQL** | PostgreSQL 14+ | Orders, payments, restaurants |
| **MongoDB** | MongoDB 5.0 | Menu items, restaurant data |
| **Redis** | Redis Cluster | Real-time cache, location cache, pub/sub |
| **Cassandra** | Cassandra 4.0 | Time-series location history |
| **Kafka** | Apache Kafka 3.x | Pub/sub for events, notifications |
| **Search** | Elasticsearch 8.x | Full-text search on restaurants |
| **Map Service** | Google Maps API | Distance, ETA, routing |
| **Payment Service** | Stripe / PayPal | Payment processing |
| **Notification** | FCM / APNs / Twilio | Push notifications, SMS |

### Core Workflow — Order Placement & Delivery

```mermaid
sequenceDiagram
    participant Customer as Customer
    participant API as API Server
    participant DB as PostgreSQL
    participant Redis as Redis
    participant PaymentSvc as Payment Service
    participant Queue as Kafka Event Queue
    participant Matcher as Driver Matcher
    participant Driver as Driver

    Customer->>API: POST /orders (restaurant, items, address)
    API->>DB: Check menu items availability
    DB-->>API: Items available
    API->>API: Calculate total, apply promo code
    API->>PaymentSvc: Authorize payment
    PaymentSvc-->>API: Payment authorized
    API->>DB: Create order (status=pending)
    API->>Redis: Cache order state
    API->>Queue: Publish order.created event
    API-->>Customer: Order confirmed (order_id, ETA)

    Queue->>Matcher: Pick up order.created event
    Matcher->>Redis: Get nearby drivers<br/>(within 5km, online)
    Redis-->>Matcher: List of 50 nearby drivers
    Matcher->>Matcher: Score drivers by:<br/>distance, rating, acceptance rate
    Matcher->>DB: Assign top driver
    Matcher->>Queue: Publish order.assigned event

    Queue->>Driver: Notification: New order
    Driver->>API: GET /available_orders
    API-->>Driver: List of available orders
    Driver->>API: POST /accept_order/{order_id}
    API->>DB: Update order (status=assigned)
    API->>Queue: Publish order.assigned event
    API-->>Driver: Order accepted, restaurant details

    Driver->>API: PUT /location (lat, lng)
    API->>Redis: Update driver location
    API->>Redis: Publish location update
    Redis-->>Customer: Location update via WebSocket

    Driver->>API: Pickup ready, send notification
    API->>Queue: Publish order.ready_for_pickup
    Queue-->>Customer: Push: "Driver arriving soon"
    Driver->>API: Mark order picked_up
    API->>DB: order.status = picked_up
    API->>Queue: Publish order.picked_up

    Driver->>API: Mark order delivered
    API->>DB: order.status = completed
    API->>PaymentSvc: Capture payment
    API->>Queue: Publish order.completed
    Queue-->>Customer: Push: "Order delivered"
```

### Step-by-Step Workflow

**Phase 1: Order Creation (< 500ms target)**
1. Customer browses restaurants (search with geospatial query + Redis cache)
2. View restaurant menu (MongoDB query, Redis cached)
3. Add items to cart
4. Enter delivery address
5. Select payment method
6. Apply promo code (Redis validation)
7. **Submit order**:
   - Validate menu items availability (DB check)
   - Calculate total (subtotal + delivery fee + tax - discount)
   - **Authorize payment** (Stripe API, must succeed before order confirmed)
   - Create order in PostgreSQL (transactional)
   - Cache order state in Redis
   - Publish `order.created` event to Kafka
   - Return success with order_id & ETA to customer

**Phase 2: Driver Matching (5-30 seconds)**
1. Kafka consumer picks up `order.created` event
2. Driver Matcher service:
   - Query Redis for drivers near restaurant (sorted set with geospatial index)
   - Filter: status=online, acceptance_rate > 80%, not currently on delivery
   - Score drivers:
     - Distance to restaurant (weight: 0.5)
     - Average rating (weight: 0.3)
     - Acceptance rate (weight: 0.2)
   - Select top N candidates (e.g., top 10)
   - ML-based ranking (if available): predict which driver most likely to accept
3. Assign order to top driver in PostgreSQL
4. Send push notification to driver's app
5. Publish `order.assigned` event

**Phase 3: Acceptance & Pickup (2-3 minutes)**
1. Driver sees notification, views order details
2. Driver can accept/reject:
   - If accept → Status = "assigned", driver starts heading to restaurant
   - If reject → Reassign to next candidate (step 2 repeat)
3. Driver's location updates every 10 seconds via `PUT /location`:
   - Store in Redis (current location)
   - Store in Cassandra (time-series history)
   - Publish location update to Kafka
   - WebSocket broadcasts to customer
4. Restaurant receives order (status = "confirmed"):
   - Mark items as "preparing"
   - When ready → mark order as "ready_for_pickup"
   - Send notification to driver
5. Driver arrives, picks up order:
   - Confirm pickup in app
   - Update order status = "picked_up"
   - Start heading to delivery address

**Phase 4: Delivery & Completion (10-30 minutes)**
1. Driver navigates to customer address (location updates every 5-10 seconds)
2. Customer sees real-time location on map via WebSocket
3. Driver arrives at delivery address:
   - Mark order "delivered"
   - Capture payment from Stripe
   - Update order status = "completed"
   - Publish `order.completed` event
4. Publish notifications to both customer & restaurant (via Kafka → Notification Service)
5. Orders table record updated with `delivered_at` timestamp

**Phase 5: Post-delivery (Optional)**
1. Customer rates driver & restaurant (Redis cache, eventually synced to PostgreSQL)
2. Driver completes order, becomes available again
3. Background job calculates new ratings/stats

---

## 6. Deep Dive

### Component 1: Real-Time Driver Matching & Assignment

**Challenge**: At peak (1,400 orders/minute), naive assignment (check all drivers in database) causes 100ms+ latency. We need to assign drivers in <1 second with optimal matching.

**Solution**: Multi-tier in-memory matching

**Architecture**:
```
Layer 1: Redis Sorted Set (Geo-spatial index)
  - Key: `drivers:online`
  - Score: Geohash (lat/lng encoded as integer)
  - Members: driver_id
  - Query time: O(N) where N = nearby drivers (~100-200)

Layer 2: Driver Profile Cache
  - Key: `driver:{driver_id}:profile`
  - Data: {rating, acceptance_rate, vehicle, current_load}
  - Query time: O(1) per driver

Layer 3: ML Ranking Model
  - Input: driver_id, distance, rating, acceptance_rate, current_load
  - Output: acceptance_probability
  - Model: Lightweight gradient boosting (100ms inference)
```

**Implementation**:
```go
type MatchingService struct {
    redis *redis.Client
    db *sql.DB
    mlModel *MLModel
}

func (m *MatchingService) AssignDriver(order *Order) error {
    // Step 1: Find nearby drivers (Redis geo-spatial)
    nearbyDrivers := m.redis.GeoRadius(ctx,
        "drivers:online",
        order.PickupLat, order.PickupLng,
        5000,  // 5km radius
        "m",   // meters
    )  // O(log N) with ~200 results

    // Step 2: Fetch driver profiles (Redis batch)
    profiles := m.fetchDriverProfiles(ctx, nearbyDrivers)
    // O(K) where K = 200 drivers, ~10ms

    // Step 3: Score drivers
    scores := m.scoreDrivers(order, profiles)
    // O(K log K) sorting, ~5ms

    // Step 4: Try matching in order
    for _, driverID := range topDrivers {
        if m.tryAssign(order, driverID) {
            return nil
        }
    }
    return ErrNoDriversAvailable
}

func (m *MatchingService) scoreDrivers(order *Order, drivers []*Driver) []Score {
    scores := make([]Score, len(drivers))
    for i, driver := range drivers {
        distance := haversineDistance(order.PickupLat, order.PickupLng,
                                      driver.Lat, driver.Lng)

        // Rule-based scoring
        score := 0.0
        score += 50 / (1 + distance/1000)  // Distance: 0-50 points
        score += driver.Rating * 10         // Rating: 0-50 points
        score += driver.AcceptanceRate * 10 // Acceptance: 0-10 points

        // ML-based adjustment
        if m.mlModel != nil {
            proba := m.mlModel.Predict(driver, order)
            score *= proba  // Adjust by acceptance probability
        }

        scores[i] = Score{driverID: driver.ID, score: score}
    }
    sort.Slice(scores, func(i, j int) bool {
        return scores[i].score > scores[j].score
    })
    return scores
}
```

**Performance**:
- Geo lookup: 10ms (Redis GEORADIUS)
- Profile fetch: 5ms (Redis batch)
- Scoring: 5ms (CPU-bound)
- ML inference: 100ms (optional, async)
- **Total**: 20-30ms per order assignment

**Trade-offs**:

| Approach | Latency | Accuracy | Complexity |
|----------|---------|----------|-----------|
| **Redis geo + rule-based** | 20-30ms | 85% (accept rate) | Low |
| **PostgreSQL geo query** | 100-500ms | 85% | Low |
| **ML-based ranking** | 100-200ms | 92% | High |
| **Full optimization (ML+geo)** | 200ms | 92% | High |

**Recommendation**: Use Redis geo + rule-based for fast assignment; run ML re-ranking async to improve future decisions.

### Component 2: Real-Time Location Tracking & WebSocket Broadcasting

**Challenge**: 2.5M concurrent WebSocket connections, 50K location updates/second. Broadcasting location to customer every 2-5 seconds without overwhelming database or network.

**Solution**: Redis Pub/Sub + WebSocket gateway pattern

**Architecture**:
```
Driver App (Mobile)
    │
    └─→ PUT /location API
        │
        └─→ Location Service (stateless, can scale)
            │
            ├─→ Update Redis: `driver:{driver_id}:location`
            │
            ├─→ Redis Pub/Sub: Publish to channel `order:{order_id}:location_updates`
            │
            └─→ WebSocket Gateway (subscribers to channel)
                │
                ├─→ Broadcast to all connected customers for order_id
                │
                └─→ Cache location in time-series DB (Cassandra) every 30s
```

**Implementation**:
```go
// Location Update Handler (API Server)
func (s *LocationService) UpdateLocation(ctx context.Context,
    driverID int64, lat, lng float64) error {

    // 1. Get driver's current order
    orderID := s.cache.Get(ctx, "driver:"+driverID+":current_order")
    if orderID == "" {
        return nil  // Driver not on delivery
    }

    // 2. Update location in Redis (O(1))
    s.cache.Set(ctx,
        "driver:"+driverID+":location",
        Location{Lat: lat, Lng: lng},
        1*time.Minute,
    )

    // 3. Publish to WebSocket subscribers (fans out to all connected users)
    s.pubsub.Publish(ctx,
        "order:"+orderID+":location_updates",
        Location{Lat: lat, Lng: lng, Timestamp: time.Now()},
    )

    // 4. Periodically save to time-series (every 30s, not every update)
    s.cache.Incr(ctx, "driver:"+driverID+":update_count", 1)
    if updateCount % 6 == 0 {  // Every 6 updates (60 seconds)
        s.timeseries.Insert(TimestampedLocation{
            DriverID: driverID,
            Lat: lat,
            Lng: lng,
            Timestamp: time.Now(),
        })
    }

    return nil
}

// WebSocket Server (stateful, runs on WebSocket gateway)
func (s *WSGateway) HandleOrderTracking(orderID string) {
    // Subscribe to location updates
    sub := s.pubsub.Subscribe(ctx, "order:"+orderID+":location_updates")

    for msg := range sub.Channel() {
        location := msg.Payload.(Location)

        // Calculate ETA (cached from map service)
        eta := s.calcETA(location)

        // Broadcast to all connected customers
        s.broadcastToOrder(orderID, LocationUpdateMsg{
            Location: location,
            ETA: eta,
        })
    }
}
```

**Network Optimization**:
- Message size: 100 bytes (lat, lng, ETA, timestamp)
- Broadcast frequency: 1 message every 2-5 seconds
- 2.5M connections × 100 bytes / 5 sec = **50 MB/s bandwidth**
- Redis Pub/Sub fan-out: O(N) subscribers, <1ms latency

**Storage Optimization**:
- Store only 1 location per 60 seconds (50K RPS → 833 writes/sec)
- Cassandra: Time-series table with hourly partitions
- Retention: 30 days (history for analytics)
- Size: 500K drivers × 1 location/min × 1440 min/day × 30 days × 100 bytes = **2.16 TB**

**Scaling Strategy**:
- WebSocket servers: 100+ instances, <25K connections per instance
- Redis Pub/Sub: Single instance (high throughput) OR cluster with sharding by order_id
- Time-series: Cassandra cluster (3+ nodes) with replication

**Trade-offs**:

| Approach | Latency | Bandwidth | Consistency | Complexity |
|----------|---------|-----------|-------------|-----------|
| **Redis Pub/Sub** | <100ms | Low (broadcast) | At-most-once | Low |
| **WebSocket + DB** | 100-500ms | Medium | Strong | High |
| **Long polling** | 5-10s | Very high | Eventual | Low |
| **gRPC streaming** | 50-100ms | Low | At-least-once | Very high |

**Recommendation**: Redis Pub/Sub + WebSocket for low-latency broadcasting at scale.

### Component 3: Payment Processing & Idempotency

**Challenge**: At 1,400 orders/minute, payment failures, network timeouts, and duplicate requests are inevitable. We must prevent double-charging and handle failures gracefully.

**Solution**: Idempotent payment processing with 3-phase commit

**Architecture**:
```
Phase 1: Authorize (Reserve funds)
  Order created → Stripe API: Authorize $33.47
  Status: "pending" → "authorized" (funds reserved for 7 days)

Phase 2: Capture (Charge funds)
  Order delivered → Capture reserved funds
  Status: "authorized" → "captured"

Phase 3: Refund (if needed)
  Customer cancels → Refund $33.47
  Status: "captured" → "refunded"
```

**Implementation**:
```go
const IdempotencyKeyTTL = 24 * time.Hour

type PaymentService struct {
    stripe *stripe.Client
    db *sql.DB
    cache *redis.Client
}

// Authorize payment with idempotency key
func (p *PaymentService) AuthorizePayment(order *Order) error {
    idempotencyKey := "payment:authorize:" + order.ID

    // Check if already processed
    if cached := p.cache.Get(ctx, idempotencyKey); cached != nil {
        return nil  // Already authorized, return success
    }

    // Call Stripe with idempotency key
    paymentIntent, err := p.stripe.PaymentIntents.New(&stripe.PaymentIntentParams{
        Amount:           stripe.Int64(int64(order.Total * 100)),  // cents
        Currency:         stripe.String("usd"),
        ConfirmationMethod: stripe.String("manual"),
        Confirm:          stripe.Bool(true),
        IdempotencyKey:   stripe.String(idempotencyKey),
    })
    if err != nil {
        return err
    }

    // Save transaction ID
    if err := p.db.Exec(`
        INSERT INTO payments (order_id, transaction_id, status)
        VALUES ($1, $2, $3)
    `, order.ID, paymentIntent.ID, "authorized"); err != nil {
        return err
    }

    // Cache success
    p.cache.Set(ctx, idempotencyKey, "authorized", IdempotencyKeyTTL)

    return nil
}

// Capture payment when order is delivered
func (p *PaymentService) CapturePayment(orderID string) error {
    // Get payment intent from DB
    payment := p.db.QueryRow(`
        SELECT transaction_id FROM payments WHERE order_id = $1
    `, orderID).Scan(&transactionID)

    // Capture funds
    _, err := p.stripe.PaymentIntents.Confirm(transactionID, &stripe.PaymentIntentParams{})
    if err != nil {
        // Likely already captured (idempotent), check DB
        p.db.Exec(`UPDATE payments SET status = $1 WHERE order_id = $2`,
                  "captured", orderID)
        return nil
    }

    // Update DB
    p.db.Exec(`UPDATE payments SET status = $1 WHERE order_id = $2`,
              "captured", orderID)

    return nil
}

// Refund payment if customer cancels
func (p *PaymentService) RefundPayment(orderID string) error {
    idempotencyKey := "payment:refund:" + orderID

    // Check if already refunded
    if cached := p.cache.Get(ctx, idempotencyKey); cached != nil {
        return nil
    }

    // Get payment details
    payment := p.db.QueryRow(`
        SELECT transaction_id, amount FROM payments WHERE order_id = $1
    `, orderID).Scan(&transactionID, &amount)

    // Issue refund
    refund, err := p.stripe.Refunds.New(&stripe.RefundParams{
        Charge:         stripe.String(transactionID),
        IdempotencyKey: stripe.String(idempotencyKey),
    })
    if err != nil {
        return err
    }

    // Update DB
    p.db.Exec(`UPDATE payments SET status = $1 WHERE order_id = $2`,
              "refunded", orderID)

    p.cache.Set(ctx, idempotencyKey, "refunded", IdempotencyKeyTTL)

    return nil
}
```

**Idempotency Strategy**:
- **Idempotency Key**: Unique identifier for request (e.g., `payment:authorize:order_123`)
- **Client**: Generates on request; retries with same key
- **Server**:
  - Check cache for idempotency key
  - If exists: return cached response (< 5ms)
  - If not: process request, cache result, return response
- **TTL**: 24 hours (covers all retries + disputes)

**Error Handling**:

| Error | Cause | Handling |
|-------|-------|----------|
| **Timeout** | Network timeout during auth | Retry with same idempotency key |
| **Declined** | Card insufficient funds | Prompt customer for new payment method |
| **Already captured** | Duplicate capture request | Return success (idempotent) |
| **Stripe API down** | Stripe unavailable | Queue payment for retry, order in "pending" state |
| **Network partition** | Service unreachable | Use circuit breaker, order in "pending" state |

**Trade-offs**:

| Approach | Consistency | Latency | Complexity |
|----------|-------------|---------|-----------|
| **Authorize only** | Weak (funds reserved) | 100-200ms | Low |
| **Authorize + Capture** | Strong (funds charged) | 200-400ms | Medium |
| **Async capture** | Eventual (delayed capture) | 100ms + background | High |

**Recommendation**: Use Authorize + Capture with idempotency keys and 24-hour cache for at-least-once semantics.

---

## 7. Scalability & Performance

### Scaling Per Layer

**API Server Layer**:
- Stateless Go services: 50-100 RPS per instance
- At 1,400 RPS peak: 28-40 instances
- Auto-scaling: Scale when CPU > 70%
- Load balancing: Round-robin with health checks

**Driver Matching Service**:
- Dedicated Go microservice: 500 assignments/second per instance
- At 1,400 orders/min (23 assignments/sec): 1 instance sufficient, 2-3 for HA
- Runs on every order creation (CPU-bound)
- Optimization: Use ML model inference async for next-order predictions

**Real-time Service (WebSocket Gateway)**:
- Node.js + Socket.io: 25K concurrent connections per instance
- At 2.5M concurrent connections: 100+ WebSocket servers
- Sticky sessions: Route customer to same WebSocket server for reconnection
- Load balancing: HAProxy with source IP affinity

**Database Layer**:
- **PostgreSQL** (Orders, Payments):
  - Write replicas: 10 per shard
  - Read replicas: 3 per shard (for order queries)
  - Sharding: By restaurant_id or time-based (hourly)
  - Connection pool: PgBouncer with 5K connections
  - Target: <10ms query latency (P99)

- **MongoDB** (Menu items):
  - Replica set: 3 nodes
  - Sharding: By restaurant_id
  - Index on {restaurant_id, is_available}
  - Target: <5ms queries

- **Redis** (Cache):
  - Redis Cluster: 10 nodes
  - Replication factor: 2
  - Eviction: LRU when memory full
  - Target: <5ms latency (P99)

- **Cassandra** (Location history):
  - Cluster: 6 nodes
  - Replication factor: 3
  - Partitioning: By driver_id + time bucket
  - Target: <10ms inserts (P99)

### Database Sharding Strategy

```
Orders Table Sharding (by restaurant_id % NUM_SHARDS):
  Shard 1: restaurant_id % 10 == 0
  Shard 2: restaurant_id % 10 == 1
  ...
  Shard 10: restaurant_id % 10 == 9

Reason: Most queries group by restaurant (get restaurant orders)

Alternatively: Shard by time (hourly):
  orders_2024_03_17_00
  orders_2024_03_17_01
  ...
  benefits: Easier archival, hot/cold split
```

### Query Optimization

**Indexes**:
```sql
-- Orders table
CREATE INDEX idx_order_status ON orders(status);
CREATE INDEX idx_order_customer ON orders(customer_id, created_at DESC);
CREATE INDEX idx_order_restaurant ON orders(restaurant_id, created_at DESC);
CREATE INDEX idx_order_payment ON orders(payment_status);

-- Menu items
CREATE INDEX idx_menu_restaurant ON menu_items(restaurant_id, is_available);

-- Driver locations
CREATE INDEX idx_driver_location_time ON driver_locations(driver_id, time DESC);
```

**Caching Strategy**:
- Menu items: Redis, 24-hour TTL (invalidate on update)
- Restaurant ratings: Redis, 6-hour TTL
- Driver profiles: Redis, 1-hour TTL
- Recent orders: Redis, 15-minute TTL (for user's order list)

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios

| Component | Failure | Impact | Mitigation |
|-----------|---------|--------|-----------|
| **Payment Service down** | Can't process orders | Circuit breaker: return error, queue order | Retry on Stripe API recovery |
| **Driver Matching down** | Can't assign drivers | Manual dispatch mode, existing driver list | Fallback: assign closest driver (sync) |
| **WebSocket gateway down** | Real-time tracking stops | Customer falls back to polling API | Auto-reconnect with exponential backoff |
| **Order DB partition** | Some orders unreachable | Route to secondary shard | Automatic failover (DNS CNAME) |
| **Redis down** | Cache miss, DB overload | Fallback to PostgreSQL (slower) | Automated Redis recovery (k8s) |
| **Kafka down** | Notifications delayed | In-memory queue as backup | Kafka recovery restarts subscriptions |
| **Map service (Google API) down** | Can't calculate ETA | Use cached ETAs, show "ETA unavailable" | Fallback provider (Mapbox) |

### Consistency & Eventual Consistency

**Strong Consistency**:
- Order status: Transactional, immediately visible
- Payment status: Captured in PostgreSQL before completion
- Menu availability: Sync updates (restaurants must confirm)

**Eventual Consistency**:
- Driver ratings: Updated async (every 100 reviews)
- Order location: 5-second delay from broadcast
- Menu items cache: 5-minute TTL (stale view possible)

**Handling Conflicts**:
```
Scenario: Customer cancels order while driver is picking up

Solution:
1. Order status: "pending_cancel" (strong)
2. Driver continues pickup (eventual sync)
3. Notification sent to driver
4. Driver marks "cancel_acknowledged"
5. Refund processed
```

### Backup & Disaster Recovery

**RPO/RTO**:
- **RPO**: < 1 hour (hourly backups)
- **RTO**: < 15 minutes (pre-warmed standby)

**Backup Strategy**:
- PostgreSQL: Hourly WAL backups + daily snapshots to S3
- MongoDB: Hourly snapshots, 30-day retention
- Redis: RDB snapshots hourly
- Multi-region: Async replication to secondary region (us-west-2)

**Failover**:
- Automated DNS failover (Route 53 health checks)
- Secondary region activated within 2 minutes
- Data sync lag: ~1 minute (acceptable for non-critical data)

---

## 9. Monitoring & Observability

### Key Metrics

| Metric | Target | Alert | Tool |
|--------|--------|-------|------|
| **Order placement latency (P99)** | < 500ms | > 1s | CloudWatch |
| **Driver matching latency (P99)** | < 100ms | > 200ms | CloudWatch |
| **Payment success rate** | > 99% | < 98% | Custom |
| **Driver acceptance rate** | > 85% | < 70% | Custom |
| **Real-time update latency** | < 2s | > 5s | Prometheus |
| **Order delivery time** | 30-45 min avg | > 60 min | BI tool |
| **API error rate** | < 0.1% | > 0.5% | CloudWatch |
| **Database query latency (P99)** | < 50ms | > 100ms | DataDog |
| **Cache hit ratio** | > 90% | < 70% | Redis metrics |
| **WebSocket connections** | Scale to load | > 2.5M | Prometheus |

### Logging & Tracing

**Structured Logging**:
```json
{
  "timestamp": "2024-03-17T10:15:32.123Z",
  "level": "info",
  "service": "food-delivery-api",
  "request_id": "req_abc123",
  "order_id": "ord_999",
  "action": "order_created",
  "user_id": "cust_456",
  "restaurant_id": "rst_123",
  "total_amount": 33.47,
  "payment_status": "authorized",
  "latency_ms": 245,
  "status_code": 201
}
```

**Distributed Tracing** (Jaeger):
- Trace: API Server (20ms) → Payment (100ms) → DB (30ms)
- Critical path analysis: Identify bottlenecks per request

**Alerting** (PagerDuty):
- P99 latency > 1s → Page on-call
- Payment success rate < 98% → Page on-call
- Order delivery time > 60min (avg) → Alert ops team
- Driver acceptance rate < 70% → Investigate supply issue

---

## 10. Trade-offs & Alternatives

| Decision | Choice | Rationale | Alternative |
|----------|--------|-----------|-------------|
| **Order Storage** | PostgreSQL (sharded) | ACID, strong consistency | MongoDB (eventual consistency) |
| **Menu Storage** | MongoDB | Flexible schema, denormalization | PostgreSQL (normalized, slower reads) |
| **Real-time Tracking** | Redis Pub/Sub + WebSocket | Low latency fan-out | Kafka (higher latency) |
| **Location History** | Cassandra | Time-series, write-heavy | InfluxDB (less scalable) |
| **Driver Matching** | Redis geo + rule-based | Fast, simple | ML-only (slow), DB queries (slow) |
| **Payment** | Authorize + Capture | Fraud protection, lower chargeback | Charge immediately (risky) |
| **Notifications** | Kafka + Firebase Cloud Messaging | Scalable, decoupled | In-process queue (fragile) |
| **Cache Invalidation** | TTL-based | Simple, no consistency issues | Event-based (complex) |

---

## 11. Summary

This food delivery system design handles 50M DAU and 1,400 orders/minute through geospatial driver matching in Redis (<100ms), multi-region PostgreSQL sharding for strong order/payment consistency, and Redis Pub/Sub for low-latency real-time tracking (< 2s). The architecture separates concerns: PostgreSQL for transactional data, MongoDB for flexible menu items, Cassandra for time-series location history, and Redis for caching and real-time pub/sub. Reliability is achieved through circuit breakers for payment failures, eventual consistency for non-critical data (ratings, tracking), automated failover with 15-minute RTO, and graceful degradation when subsystems fail.

---

## 12. References

- **Uber's Architecture**: https://www.uber.com/en-US/blog/
- **DoorDash Tech Blog**: https://doordash.engineering/
- **Real-time Systems**: Redis Streams documentation — https://redis.io/docs/data-types/streams/
- **Distributed Tracing**: Jaeger — https://www.jaegertracing.io/
- **DDIA Book**: Chapters 5-7 (Replication, Consensus, Transactions)
- **Geo-spatial Indexing**: PostGIS Documentation — https://postgis.net/
- **Location-based Services**: Google S2 Geometry — https://s2geometry.io/
