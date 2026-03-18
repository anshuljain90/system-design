# System Design: Amazon E-Commerce Platform

## 1. Requirements Clarification

### Functional Requirements (FRs)
- Users can browse products by category and search
- Advanced filtering: price range, reviews, ratings, in-stock status
- Product detail pages with images, reviews, ratings
- Shopping cart with add/remove/quantity management
- Checkout flow with multiple payment methods
- Order management: history, status tracking, cancellation
- Inventory management for sellers and logistics
- Review and rating system
- Wish list / Save for later functionality

### Non-Functional Requirements (NFRs)
- **Availability**: 99.95% uptime
- **Latency**: Homepage < 500ms, search < 800ms, checkout < 2s
- **Consistency**: Strong consistency for inventory/checkout, eventual for reviews
- **Throughput**: 300M DAU, 5M concurrent users peak, 100K RPS
- **Storage**: 500M products, 5B orders, 2B reviews
- **Bandwidth**: Estimated 20 Gbps for product images, videos

### Out of Scope
- Fraud detection / Risk scoring
- Seller fulfillment by Amazon (FBA) internals
- Prime membership benefits integration
- Recommendations engine (separate system)
- Mobile app-specific features
- International tax/customs logistics

---

## 2. Back-of-the-Envelope Estimation

### Scale & Traffic
- **DAU**: 300M users
- **Concurrent Users (Peak)**: 5M (peak shopping hours)
- **Requests Per Second (RPS)**:
  - Browse/Search: 40K RPS
  - Product detail: 30K RPS
  - Cart operations: 15K RPS
  - Checkout/Payment: 10K RPS (5 orders/user/month)
  - Reviews/Ratings: 5K RPS
  - **Total: ~100K RPS**

### Storage Estimation

| Component | Quantity | Size | Total |
|-----------|----------|------|-------|
| Product Catalog | 500M products | 100KB metadata | 50TB |
| Product Images | 500M products × 5 images | 2MB avg | 5PB |
| Product Videos | 100M products | 500MB avg | 50PB |
| Orders | 5B orders (lifetime) | 10KB | 50TB |
| Order Items | 5B orders × 2.5 items | 5KB | 125TB |
| Reviews | 2B reviews | 5KB | 10TB |
| Inventory Snapshots | Daily snapshots | ~50GB/day | 18TB/year |
| User Data | 300M users | 5KB | 1.5TB |
| **Total Database** | — | — | **~200TB** |
| **Object Storage (Images/Videos)** | — | — | **~55PB** |
| **Cache** | — | — | **100TB** |

### Bandwidth Estimation
- **Image delivery**: 500M products × 5 images × 100 requests/day = 250B image requests/day
  - 250B requests × 500KB avg = 125 Exabytes/day (too high, use CDN caching)
  - With 90% CDN cache hit: 12.5 Exabytes/day egress from origin
- **API responses**: 100K RPS × 50KB = 5 Gbps
- **Checkout**: 10K RPS × 500KB = 5 Gbps
- **Total**: ~20 Gbps baseline, 100 Gbps peak

### Cache Sizing
- Product metadata cache: 100M hot products × 200KB = 20TB
- Product images (thumbnails): 50M × 100KB = 5TB
- Cart sessions: 5M concurrent × 100KB = 500GB
- Inventory cache: 10M hot products × 1KB = 10GB
- **Total: 25-30TB hot cache, 100TB warm**

---

## 3. API Design

### REST Endpoints

#### Product Browse & Search
```
GET /api/v1/products?category=electronics&sort=price_asc&page=1&limit=50
- Response: {
    products: [{
      id, title, price, rating, reviews_count,
      thumbnail_url, is_prime_eligible
    }],
    total_count, has_next_page, filters
  }

GET /api/v1/products/:product_id
- Response: {
    id, title, description, price, original_price,
    images: [url, ...], videos: [url, ...],
    rating: { avg, count }, reviews_summary,
    seller_id, seller_name, seller_rating,
    inventory: { quantity, in_stock },
    specifications: [{ key, value }],
    related_products: [...]
  }

GET /api/v1/search?q=laptop&filters=price:1000-2000&sort=relevance
- Response: {
    products: [...],
    facets: { price_ranges, brands, ratings },
    total_results
  }

GET /api/v1/products/:product_id/reviews?sort=helpful&page=1&limit=10
- Response: {
    reviews: [{
      id, author, rating, title, content,
      verified_purchase, helpful_count, date
    }],
    total_count, summary
  }
```

#### Shopping Cart
```
POST /api/v1/cart/items
- Request: { product_id, quantity, seller_id }
- Response: {
    cart_id, item_id, product_id, quantity,
    price, subtotal, cart_total
  }

GET /api/v1/cart
- Response: {
    cart_id, items: [...], subtotal, taxes, shipping, total,
    estimated_delivery
  }

PUT /api/v1/cart/items/:item_id
- Request: { quantity }
- Response: { success: true, new_total }

DELETE /api/v1/cart/items/:item_id
- Response: { success: true, cart_total }
```

#### Orders & Checkout
```
POST /api/v1/checkout/initiate
- Request: { cart_id, shipping_address, billing_address }
- Response: {
    checkout_session_id, order_id (reserved),
    total_amount, payment_methods_available
  }

POST /api/v1/checkout/payments
- Request: {
    checkout_session_id, payment_method_id,
    amount, currency
  }
- Response: {
    payment_id, status: "pending|success|failed",
    transaction_id, order_id
  }

POST /api/v1/orders/:order_id/confirm
- Response: {
    order_id, status: "confirmed", confirmation_number,
    estimated_delivery, tracking_info
  }

GET /api/v1/orders
- Response: {
    orders: [{
      id, date, total, status, items_count,
      estimated_delivery, actions: [...]
    }],
    total_count
  }

GET /api/v1/orders/:order_id
- Response: {
    id, date, items: [...], shipping, total,
    status_timeline: [{ status, timestamp }],
    tracking, seller_contact
  }

POST /api/v1/orders/:order_id/cancel
- Response: { success: true, reason_required: true }
```

#### Inventory Management
```
POST /api/v1/inventory/update
- Request: {
    product_id, seller_id, quantity, price,
    restocking_date (if out of stock)
  }
- Response: { success: true, new_quantity }

GET /api/v1/inventory/:product_id
- Response: {
    product_id, warehouse_locations: [{
      location, quantity, restock_date
    }]
  }
```

#### Reviews & Ratings
```
POST /api/v1/products/:product_id/reviews
- Request: {
    order_item_id, rating: 1-5, title, content,
    images: [photo_urls]
  }
- Response: { review_id, product_id, status: "pending" }

PUT /api/v1/reviews/:review_id
- Request: { rating, title, content }
- Response: { success: true }

DELETE /api/v1/reviews/:review_id
- Response: { success: true }

POST /api/v1/reviews/:review_id/helpful
- Request: { helpful: true }
- Response: { helpful_count }
```

#### Wish List
```
POST /api/v1/wishlist/items
- Request: { product_id }
- Response: { wishlist_item_id, product_id }

GET /api/v1/wishlist
- Response: { items: [...], total_count }

DELETE /api/v1/wishlist/items/:wishlist_item_id
- Response: { success: true }
```

---

## 4. Data Model / Schema Design

### Database Choice
- **Primary DB**: PostgreSQL (orders, users, cart - strong consistency)
- **Product Catalog**: PostgreSQL + Elasticsearch (searchability)
- **Inventory**: Redis + PostgreSQL (fast lookups + durability)
- **Reviews**: Cassandra (time-series, high write volume, 2B reviews)
- **Images/Videos**: S3/CloudFront (CDN-backed object storage)
- **Cache**: Redis (cart, sessions, product metadata)

### Schema Design

#### Users Table
```sql
CREATE TABLE users (
  id BIGINT PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255),
  name VARCHAR(255),
  phone VARCHAR(20),
  default_address_id BIGINT,
  membership_tier VARCHAR(20),
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  INDEX idx_email(email),
  FOREIGN KEY (default_address_id) REFERENCES user_addresses(id)
);
```

#### User Addresses Table
```sql
CREATE TABLE user_addresses (
  id BIGINT PRIMARY KEY,
  user_id BIGINT NOT NULL,
  type VARCHAR(20),
  street VARCHAR(255),
  city VARCHAR(100),
  state VARCHAR(100),
  postal_code VARCHAR(20),
  country VARCHAR(100),
  is_default BOOLEAN,
  created_at TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id),
  INDEX idx_user_id(user_id)
);
```

#### Products Table
```sql
CREATE TABLE products (
  id BIGINT PRIMARY KEY,
  title VARCHAR(500) NOT NULL,
  description TEXT,
  category_id INT,
  brand VARCHAR(255),
  manufacturer VARCHAR(255),
  asin VARCHAR(20) UNIQUE,
  list_price DECIMAL(10,2),
  rating FLOAT,
  review_count INT,
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  is_active BOOLEAN DEFAULT TRUE,
  INDEX idx_category(category_id),
  INDEX idx_brand(brand),
  INDEX idx_rating(rating DESC),
  FULLTEXT INDEX idx_title_description(title, description)
);
```

#### Product_Images Table
```sql
CREATE TABLE product_images (
  id BIGINT PRIMARY KEY,
  product_id BIGINT NOT NULL,
  image_url TEXT NOT NULL,
  s3_key VARCHAR(255),
  alt_text VARCHAR(255),
  position INT,
  is_primary BOOLEAN DEFAULT FALSE,
  uploaded_at TIMESTAMP,
  FOREIGN KEY (product_id) REFERENCES products(id),
  INDEX idx_product_id(product_id)
);
```

#### Inventory Table (High Write Volume)
```sql
CREATE TABLE inventory (
  id BIGINT PRIMARY KEY,
  product_id BIGINT NOT NULL,
  seller_id BIGINT NOT NULL,
  warehouse_location_id INT,
  quantity INT NOT NULL,
  reserved_quantity INT DEFAULT 0,
  available_quantity INT GENERATED ALWAYS AS (quantity - reserved_quantity),
  price DECIMAL(10,2),
  restock_date DATE,
  updated_at TIMESTAMP DEFAULT NOW() ON UPDATE NOW(),
  FOREIGN KEY (product_id) REFERENCES products(id),
  UNIQUE KEY unique_product_seller_location(product_id, seller_id, warehouse_location_id),
  INDEX idx_product_id(product_id),
  INDEX idx_availability(available_quantity, updated_at)
);
```

#### Orders Table
```sql
CREATE TABLE orders (
  id BIGINT PRIMARY KEY,
  user_id BIGINT NOT NULL,
  order_number VARCHAR(50) UNIQUE,
  status VARCHAR(50),
  subtotal DECIMAL(10,2),
  shipping_cost DECIMAL(10,2),
  tax DECIMAL(10,2),
  total DECIMAL(10,2),
  shipping_address_id BIGINT,
  billing_address_id BIGINT,
  ordered_at TIMESTAMP,
  shipped_at TIMESTAMP,
  delivered_at TIMESTAMP,
  cancelled_at TIMESTAMP,
  cancellation_reason TEXT,
  created_at TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id),
  INDEX idx_user_id(user_id),
  INDEX idx_status(status),
  INDEX idx_ordered_at(ordered_at DESC)
);
```

#### Order_Items Table
```sql
CREATE TABLE order_items (
  id BIGINT PRIMARY KEY,
  order_id BIGINT NOT NULL,
  product_id BIGINT NOT NULL,
  seller_id BIGINT,
  quantity INT,
  price_at_purchase DECIMAL(10,2),
  subtotal DECIMAL(10,2),
  fulfillment_status VARCHAR(50),
  tracking_number VARCHAR(100),
  shipped_at TIMESTAMP,
  delivered_at TIMESTAMP,
  FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE,
  INDEX idx_order_id(order_id),
  INDEX idx_product_id(product_id)
);
```

#### Carts Table
```sql
CREATE TABLE carts (
  id BIGINT PRIMARY KEY,
  user_id BIGINT NOT NULL,
  total_items INT,
  subtotal DECIMAL(10,2),
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  expires_at TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id),
  INDEX idx_user_id(user_id),
  INDEX idx_expires_at(expires_at)
);
```

#### Cart_Items Table
```sql
CREATE TABLE cart_items (
  id BIGINT PRIMARY KEY,
  cart_id BIGINT NOT NULL,
  product_id BIGINT NOT NULL,
  seller_id BIGINT,
  quantity INT,
  price DECIMAL(10,2),
  added_at TIMESTAMP,
  updated_at TIMESTAMP,
  FOREIGN KEY (cart_id) REFERENCES carts(id) ON DELETE CASCADE,
  FOREIGN KEY (product_id) REFERENCES products(id),
  UNIQUE KEY unique_cart_product(cart_id, product_id, seller_id),
  INDEX idx_cart_id(cart_id)
);
```

#### Reviews Table (Cassandra)
```
CREATE TABLE reviews (
  product_id BIGINT,
  review_id UUID,
  user_id BIGINT,
  rating INT,
  title TEXT,
  content TEXT,
  verified_purchase BOOLEAN,
  helpful_count INT,
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  PRIMARY KEY (product_id, created_at DESC, review_id)
);
```

#### Payments Table (Sensitive - PCI Compliance)
```sql
CREATE TABLE payments (
  id BIGINT PRIMARY KEY,
  order_id BIGINT NOT NULL,
  user_id BIGINT,
  payment_method_id BIGINT,
  amount DECIMAL(10,2),
  currency VARCHAR(3),
  status VARCHAR(50),
  transaction_id VARCHAR(255),
  processor_response_code VARCHAR(10),
  created_at TIMESTAMP,
  FOREIGN KEY (order_id) REFERENCES orders(id),
  INDEX idx_order_id(order_id),
  INDEX idx_transaction_id(transaction_id)
);
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌────────────────────────────────────────────────────────────┐
│                     CLIENT LAYER                           │
│              (Web, Mobile, Desktop)                         │
└────────────────┬─────────────────────────────────────────┬─┘
                 │ HTTPS                                  │
         ┌───────▼────────┐                        ┌──────▼──────┐
         │ CDN/Cache      │                        │  API Gateway│
         │ (CloudFront)   │                        │  (AWS ALB)  │
         │ Images, CSS    │                        │ Auth, Rate  │
         └────────────────┘                        │ Limiting    │
                                                   └──────┬──────┘
                                                          │
        ┌─────────────────────────┬──────────────────────┼─────────────┐
        │                         │                      │             │
    ┌───▼────────┐         ┌─────▼──────┐        ┌──────▼────┐   ┌───▼───┐
    │   Product  │         │   Cart &   │        │  Checkout │   │Search │
    │   Service  │         │   Order    │        │  Service  │   │Service│
    │            │         │   Service  │        │           │   │(ES)   │
    │ (50 svcs)  │         │(50 svcs)   │        │(30 svcs)  │   └───┬───┘
    └───┬────────┘         └─────┬──────┘        └──────┬────┘       │
        │                        │                      │            │
    ┌───┴────────┬────────┬──────┴──────┬─────────────┬┴────┬───────┘
    │            │        │             │             │     │
┌───▼─┐   ┌─────▼──┐  ┌──▼────┐  ┌────▼──┐  ┌──────▼┐ │
│  PG │   │ Redis  │  │Search │  │  S3   │  │Events │ │
│  (  │   │Cluster │  │(ES)   │  │(CDN)  │  │(Kafka)│ │
│Orders│  │(Cache) │  │       │  │       │  │       │ │
│Users │  │        │  │100TB  │  │ 50PB  │  │       │ │
│Carts │  │ 50TB   │  │       │  │Images │  │       │ │
│Inv  │   │        │  │       │  │Videos │  │       │ │
└───┬─┘   └────────┘  └───────┘  └───────┘  └──────┬─┘
    │                                              │
    └──────────────────┬─────────────────────────┘
                       │
                   ┌───▼────┐
                   │Cassandra│
                   │Reviews  │
                   │(2B rows)│
                   └─────────┘

┌────────────────────────────────────────────────────────────┐
│          Background Services                               │
│  - Inventory sync (multi-warehouse)                         │
│  - Order fulfillment (shipping integration)                 │
│  - Analytics aggregation                                    │
│  - Notification service (SMS, Email, Push)                  │
│  - Fraud detection                                          │
└────────────────────────────────────────────────────────────┘
```

### Component Table

| Component | Technology | Purpose | Scale |
|-----------|-----------|---------|-------|
| API Gateway | AWS ALB + Kong | Request routing, auth, rate-limiting | 100K RPS |
| Product Service | Node.js/Java | Product catalog, metadata | 30-50 instances |
| Cart Service | Java/Go | Shopping cart, reservations | 40-60 instances |
| Order Service | Java | Order processing, fulfillment | 40-50 instances |
| Checkout Service | Java | Payment orchestration, validation | 20-30 instances |
| Search Service | Elasticsearch | Full-text search, facets | 10-node cluster |
| Primary DB | PostgreSQL | Orders, users, carts, inventory | 10-node + replicas |
| Product Cache | Redis | Product metadata, price cache | 10 nodes, 50GB |
| Session Cache | Redis | Shopping carts, sessions | 5 nodes, 100GB |
| Inventory Store | Redis + PostgreSQL | Stock levels (Redis for speed) | 5 nodes + sync |
| Review Storage | Cassandra | 2B reviews, time-series | 8-node cluster |
| Image/Video CDN | S3 + CloudFront | 50PB of media with 90% cache hit | 200+ edge locations |
| Event Bus | Kafka | Order events, inventory changes | 5-node cluster |
| Notification | SNS/SES/FCM | Transactional emails, push | Event-driven |
| Payment Gateway | Stripe/PayPal | PCI-compliant payment processing | Third-party |

### Core Workflow with Sequence Diagram

```mermaid
sequenceDiagram
    participant User as User
    participant Web as Web Client
    participant Gateway as API Gateway
    participant ProductSvc as Product Service
    participant Cache as Redis Cache
    participant CartSvc as Cart Service
    participant CheckoutSvc as Checkout Service
    participant Payment as Payment Gateway
    participant OrderSvc as Order Service
    participant DB as PostgreSQL
    participant Kafka as Kafka Event Bus

    User->>Web: Browse products
    Web->>Gateway: GET /products?category=electronics
    Gateway->>Cache: GET products:electronics:page1
    alt Cache Hit
        Cache-->>Gateway: Products list
    else Cache Miss
        Gateway->>ProductSvc: Fetch products
        ProductSvc->>DB: SELECT * FROM products
        DB-->>ProductSvc: 50 products
        ProductSvc-->>Gateway: Format response
        Gateway->>Cache: SET products:electronics:page1 (TTL: 1hr)
    end
    Gateway-->>Web: { products: [...] }

    User->>Web: Click on product
    Web->>Gateway: GET /products/:id
    Gateway->>Cache: GET product:{id}
    alt Cache Hit
        Cache-->>Gateway: Product details
    else Cache Miss
        Gateway->>ProductSvc: GET product by ID
        ProductSvc->>DB: SELECT * FROM products
        ProductSvc->>ProductSvc: Join with images, reviews
        ProductSvc-->>Gateway: Full product
        Gateway->>Cache: SET product:{id} (TTL: 6hr)
    end
    Gateway-->>Web: { product details, images, reviews }

    User->>Web: Add to cart
    Web->>Gateway: POST /cart/items (product_id: 123, quantity: 2)
    Gateway->>CartSvc: Add to cart
    CartSvc->>Cache: GET cart:{user_id}
    alt Cart exists
        Cache-->>CartSvc: Current cart
    else New cart
        CartSvc->>DB: INSERT INTO carts
        DB-->>CartSvc: cart_id
    end
    CartSvc->>DB: INSERT INTO cart_items
    CartSvc->>Cache: SET cart:{user_id} (updated)
    CartSvc-->>Gateway: { item_added, cart_total }

    User->>Web: Proceed to checkout
    Web->>Gateway: POST /checkout/initiate
    Gateway->>CheckoutSvc: Initiate checkout session
    CheckoutSvc->>CartSvc: GET /cart
    CartSvc->>Cache: Retrieve full cart
    Cache-->>CartSvc: Cart items
    CartSvc-->>CheckoutSvc: Items with current prices
    CheckoutSvc->>DB: Verify inventory
    CheckoutSvc->>Cache: Reserve inventory
    CheckoutSvc->>DB: INSERT INTO orders (status='pending')
    DB-->>CheckoutSvc: order_id
    CheckoutSvc-->>Gateway: { checkout_session_id, order_id, total }

    User->>Web: Enter payment details
    Web->>Gateway: POST /checkout/payments
    Gateway->>CheckoutSvc: Process payment
    CheckoutSvc->>Payment: Call payment gateway (Stripe)
    Payment-->>CheckoutSvc: { transaction_id, status: success }
    CheckoutSvc->>DB: UPDATE orders SET status='confirmed'
    CheckoutSvc->>Kafka: emit("order.confirmed", order_id)
    CheckoutSvc-->>Gateway: { order_id, confirmation }

    par Background Processing
        Kafka->>OrderSvc: Consume order.confirmed event
        OrderSvc->>DB: INSERT INTO order_items (fulfillment_status='processing')
        OrderSvc->>Kafka: emit("order.processing", order_id)
    and
        Kafka->>CartSvc: Consume order.confirmed
        CartSvc->>DB: DELETE FROM cart_items
        CartSvc->>Cache: DEL cart:{user_id}
    and
        Kafka->>ProductSvc: Consume order.confirmed
        ProductSvc->>DB: UPDATE inventory SET reserved_quantity++
    end

    User->>Web: View orders
    Web->>Gateway: GET /orders
    Gateway->>Cache: GET user_orders:{user_id}
    alt Cache Hit
        Cache-->>Gateway: Orders
    else Cache Miss
        Gateway->>OrderSvc: GET user orders
        OrderSvc->>DB: SELECT * FROM orders WHERE user_id
        OrderSvc-->>Gateway: Orders list
        Gateway->>Cache: SET user_orders:{user_id} (TTL: 5min)
    end
    Gateway-->>Web: { orders: [...] }
```

### Core Workflow - Step by Step

1. **Browse & Search**
   - User lands on homepage, API Gateway routes to Product Service
   - Product Service checks Redis for cached category products
   - If cache hit, returns immediately (< 100ms)
   - If miss, queries PostgreSQL, formats response, caches for 1-6 hours
   - Search requests go to Elasticsearch for full-text matching with facets

2. **Product Detail**
   - User clicks product, requests full details
   - Product Service aggregates: product metadata + images + review summary
   - Inventory status fetched from Redis (sub-millisecond)
   - Related products served from cache or computed on-demand
   - Images served by CloudFront CDN (90% cache hit)

3. **Add to Cart**
   - Cart Service retrieves user's cart from Redis (or creates new)
   - Validates product exists, checks basic inventory
   - Adds item to cart_items table, updates Redis cache
   - Response includes updated cart total with taxes/shipping estimated

4. **Checkout Initiation**
   - Checkout Service validates cart items (real-time price/inventory check)
   - Reserves inventory in Redis + PostgreSQL
   - Creates Order record with status "pending"
   - Returns checkout session with payment method options

5. **Payment Processing**
   - Checkout Service calls PCI-compliant Payment Gateway (Stripe/PayPal)
   - Tokenized card details sent to external processor
   - Upon success, Order status → "confirmed"
   - Publishes order.confirmed event to Kafka

6. **Order Fulfillment**
   - Kafka consumers process event asynchronously
   - OrderSvc creates order_items records with fulfillment_status = "processing"
   - ProductSvc decrements available inventory (reserved → sold)
   - CartSvc clears user's cart from cache and DB
   - Notification service sends confirmation email

7. **Order Tracking**
   - User queries GET /orders from cache (5-min TTL)
   - Order status pulled from PostgreSQL
   - Tracking updates via webhook from shipping provider
   - Real-time status synced to user via WebSocket or polling

---

## 6. Deep Dive

### 6.1 Inventory Management (High Contention)

#### Problem
- 500M products, multi-warehouse architecture
- Overselling risk if not synchronized properly
- High write volume (1000s of order/min reducing inventory)
- Strong consistency required

#### Trade-offs

| Approach | Pros | Cons |
|----------|------|------|
| **DB-Only (Pessimistic Locking)** | Consistent, simple | Slow (lock contention), poor concurrency |
| **Cache + DB (Eventual Consistency)** (chosen) | Fast reads, eventual sync | Risk of overselling if cache/DB diverge |
| **Event Sourcing** | Full audit trail, replays | Complex, high latency for reads |
| **Distributed Transactions (2PC)** | Strong consistency | Slow, reduced availability |

#### Implementation
```
Dual-Layer Inventory:

Layer 1: Redis (Hot Cache)
- Key: inventory:{product_id}:{warehouse}
- Value: { quantity, reserved, available }
- TTL: 5 minutes
- Used for: Instant availability checks

Layer 2: PostgreSQL (Source of Truth)
- inventory table with reservations
- ACID transactions, replication, backup
- Used for: Durability, dispute resolution

Workflow:

1. Check Inventory:
   - Query Redis first (< 1ms)
   - If not present, query PostgreSQL + populate cache
   - Return availability status

2. Reserve on Order:
   - IN TRANSACTION:
     - SELECT quantity, reserved FROM inventory WHERE product_id FOR UPDATE (lock row)
     - Check available >= requested
     - UPDATE inventory SET reserved = reserved + qty
     - COMMIT
   - Async: UPDATE Redis to reflect reservation

3. Confirm/Cancel Order:
   - CONFIRM: UPDATE inventory SET quantity = quantity - reserved
   - CANCEL: UPDATE inventory SET reserved = reserved - qty
   - Both: Sync updated values to Redis

4. Restock:
   - Direct update to PostgreSQL (warehouse scan)
   - Invalidate Redis cache
   - Background job syncs to all replicas

Risk Mitigation:
- Oversell threshold: Allow +5% temporary overselling
- Daily reconciliation job: Compare Redis vs PostgreSQL
- Alert if divergence > 1%
```

---

### 6.2 Payment Processing (PCI Compliance)

#### Problem
- Handle 10K payment requests/second
- Never touch raw card data
- Integrate with multiple payment providers
- Fraud detection
- Idempotency (retry safety)

#### Trade-offs

| Approach | Pros | Cons |
|----------|------|------|
| **Third-Party Gateway (Stripe)** (chosen) | PCI DSS Level 1, secure, multi-method | Cost (2.2% + 30¢), external dependency |
| **Self-Hosted with HSM** | Full control, cheaper at scale | PCI DSS compliance burden, complex |
| **Payment Processor API Only** | No card handling | Limited features, slower |

#### Implementation
```
Payment Flow (PCI-Secure):

Client Side:
1. User enters card in iframe (Stripe Hosted Fields)
   - NO card data touches your server
2. Stripe.js tokenizes card → token (e.g., tok_visa_4242)
3. Token sent to Checkout Service

Server Side:
1. Checkout Service receives token + amount
2. Call Stripe API: charges.create(token, amount, metadata)
3. Stripe returns: transaction_id, status, risk_level

Payment Record (Encrypted):
- DO NOT store: card number, CVV, expiry
- DO store: last_4_digits, token (for recurring)
- Encrypt sensitive fields at rest (AWS KMS)

Idempotency:
- Generate idempotency_key = hash(user_id, order_id, amount)
- Send with every Stripe call
- Stripe deduplicates retries (safety net)

Error Handling:
```
{
  "status": "pending",         // Before Stripe responds
  "error": "payment_failed",   // Stripe returns error
  "status": "confirmed"        // Stripe returns success
}

Retry logic:
- Pending (timeout): retry with exponential backoff
- Failed: prompt user to retry
- Confirmed: send confirmation, mark complete
```

3D Secure (SCA Compliance):
- For EU/UK transactions: 3DS2 required
- Stripe handles auth flow
- Charge created only after successful verification

Fraud Detection:
- Stripe's radar: ML-based fraud scoring
- Decline transactions with risk_level > threshold
- Manual review queue for medium-risk
```

---

### 6.3 Search with Elasticsearch

#### Problem
- Full-text search across 500M products + 2B reviews
- Support typos, synonyms, faceted filtering
- Sub-800ms response time
- Relevance ranking

#### Trade-offs

| Approach | Pros | Cons |
|----------|------|------|
| **PostgreSQL FULLTEXT** | Single system, ACID | Slow (full-text is not optimized), poor relevance |
| **Elasticsearch** (chosen) | Fast, great relevance, faceting, scaling | Extra system, eventual consistency |
| **Algolia/Meilisearch** | Managed, hosted, UX optimized | Cost-prohibitive (100K+ RPS), customization limits |

#### Implementation
```
Index Structure:

Products Index:
{
  "products": {
    "mappings": {
      "properties": {
        "id": { "type": "keyword" },
        "title": {
          "type": "text",
          "analyzer": "standard",
          "fields": {
            "keyword": { "type": "keyword" },
            "suggest": { "type": "completion" }
          }
        },
        "description": { "type": "text" },
        "category": { "type": "keyword" },
        "brand": { "type": "keyword" },
        "price": { "type": "scaled_float", "scaling_factor": 100 },
        "rating": { "type": "float" },
        "review_count": { "type": "integer" },
        "created_at": { "type": "date" },
        "seller_id": { "type": "keyword" }
      }
    }
  }
}

Query Example:
GET /products/_search
{
  "query": {
    "bool": {
      "must": [
        {
          "multi_match": {
            "query": "laptop",
            "fields": ["title^3", "description^2", "brand"],
            "fuzziness": "AUTO"  // Handles typos
          }
        }
      ],
      "filter": [
        { "range": { "price": { "gte": 500, "lte": 2000 } } },
        { "term": { "category": "electronics" } },
        { "range": { "rating": { "gte": 4.0 } } }
      ]
    }
  },
  "aggs": {
    "brands": { "terms": { "field": "brand", "size": 10 } },
    "price_ranges": { "histogram": { "field": "price", "interval": 100 } },
    "ratings": { "range": { "field": "rating", "ranges": [...] } }
  }
}

Indexing:
- Logstash pipeline: PostgreSQL → Elasticsearch
- Refresh: Every 30 seconds (near real-time)
- Full reindex: Weekly (parallel with old index, switch with alias)

Scaling:
- 10-node cluster (data + master nodes)
- Sharding: 10 shards × 1 replica = 20 copies total
- Single shard can handle 50K QPS (queries distributed)
```

---

## 7. Scalability & Performance

### API Layer Scaling
```
Current: 100K RPS

Horizontal Scaling:
- Stateless services: easy to add instances
- Auto-scaling groups: trigger on CPU > 70%
- Load balancing: AWS ALB distributes traffic
- Typical peak: 150-200 instances per service

Database Scaling:

Read Scaling:
- Read replicas: 3-5 replicas for high-read services
- Connection pooling: PgBouncer (10K virtual from 500 physical)
- Query optimization: Indexes on user_id, order_id, product_id

Write Scaling:
- Single primary (AWS RDS Multi-AZ failover)
- Asynchronous writes: Inventory updates → Kafka → async processing
- Partitioning: Orders by date, reviews by product_id

Cache Scaling:
- Redis Cluster: consistent hashing across 20 nodes
- Replication: 1 replica per shard for HA
- Memory: 100GB total (50GB products, 50GB carts)
```

### Search Scaling
```
Elasticsearch Scaling:
- 10-node cluster (split: 5 data, 3 master, 2 ingest)
- Shard allocation: Hot (current month) on fast SSD nodes
- Index rotation: alias switches between old/new indexes weekly
- Query parallelism: 10 shards × 5 nodes = distributed queries
```

### Checkout Scaling
```
Payment Processing:
- 30 instances of Checkout Service (stateless)
- Database: dedicated order transaction table
- Kafka: event-driven asynchronous processing
- Circuit breaker: If payment gateway slow, queue requests

Under 10K RPS payment load:
- 30 instances × 300 req/instance/sec = 9K capacity
- Auto-scale to 40 instances for 10K+ RPS
```

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios

| Scenario | Impact | Mitigation |
|----------|--------|-----------|
| **PostgreSQL primary down** | Orders blocked (10K RPS) | Failover to replica (30s), read-only cache |
| **Elasticsearch cluster down** | Search broken (40K RPS) | In-memory search fallback, static categories |
| **Inventory cache down** | Inventory checks slow but work | Fallback to DB (100ms vs 1ms) |
| **S3 down** | Product images unavailable | CloudFront cache holds (90% hit rate) |
| **Kafka down** | Fulfillment delayed (async) | Dead letter queue, replay on recovery |
| **Payment gateway timeout** | Checkout hangs | Retry with exponential backoff, manual queue |

### Durability & Consistency
```
Write Safety:
- PostgreSQL: Synchronous replication to >= 2 nodes
- Kafka: min.insync.replicas = 2 (at least 2 brokers ack)

Data Consistency:
- Orders: Strong consistency (ACID transactions)
- Inventory: Eventual consistency with 5-min window
- Reviews: Eventual consistency (read-after-write within 30s)

Backups:
- PostgreSQL: Continuous WAL archival to S3
- RTO: 1 hour, RPO: 1 minute
- Daily snapshots for point-in-time recovery
- Disaster recovery: monthly drills
```

### Availability
```
Target: 99.95% (22 min/month downtime)

Multi-Region Setup:
- Active-active: US-East, US-West, EU
- Replication lag: < 5 seconds
- Failover: automatic via Route 53 health checks

Per-Component Redundancy:
- No single point of failure
- All critical services: 3+ instances
- All databases: 3+ nodes
```

---

## 9. Monitoring & Observability

### Key Metrics

| Metric | Target | Tool | Alert Threshold |
|--------|--------|------|-----------------|
| **API Latency (P99)** | < 800ms | Prometheus | > 2000ms |
| **Checkout Latency (P99)** | < 2s | New Relic APM | > 5s |
| **Search Latency (P95)** | < 500ms | Elasticsearch metrics | > 1000ms |
| **Inventory Sync Lag** | < 5min | Custom metrics | > 15min |
| **Order Success Rate** | > 99.5% | Application logs | < 98% |
| **Payment Success Rate** | > 99.8% | Stripe webhooks | < 99.5% |
| **Database Replication Lag** | < 100ms | PostgreSQL metrics | > 1s |
| **Cache Hit Ratio** | > 80% | Redis INFO | < 70% |
| **Availability** | > 99.95% | Uptime monitoring | < 99.90% |

### Logging & Tracing

```
Distributed Tracing:
- OpenTelemetry + Jaeger
- Trace ID: injected in every request
- Spans: API → Service → DB → Cache
- Sample rate: 0.1% (100 traces/sec at 100K RPS)

Logging:
- Structured JSON: { timestamp, service, trace_id, order_id, user_id, event }
- Log levels: INFO (key milestones), WARN (degradation), ERROR (failures)
- Aggregation: ELK Stack (Elasticsearch + Logstash + Kibana)
- Retention: 30 days hot, 1 year archived

Key Events Logged:
- Order creation, confirmation, cancellation
- Payment success/failure with error codes
- Inventory updates and discrepancies
- API errors and exceptions
- Search queries (for analytics)
- User authentication events
```

---

## 10. Trade-offs & Alternatives

### Decision Summary Table

| Decision | Choice | Rationale | Alternative |
|----------|--------|-----------|-------------|
| **Product DB** | PostgreSQL | Strong consistency for orders, ACID transactions | MongoDB (weaker consistency) |
| **Search** | Elasticsearch | Sub-100ms full-text, excellent relevance tuning | Solr (older), Algolia (cost-prohibitive) |
| **Inventory Sync** | Cache + DB eventual consistency | Fast reads, acceptable eventual sync window | Strong consistency (slower) |
| **Payment** | Third-party gateway (Stripe) | PCI compliance, multi-method support | Self-hosted (compliance burden) |
| **Reviews Storage** | Cassandra | Time-series optimized, 2B rows, high writes | PostgreSQL (slower for analytics) |
| **Image Delivery** | CDN (CloudFront) | Global distribution, 90% cache hit | Self-managed CDN (cost, complexity) |
| **Order Processing** | Event-driven (Kafka) | Asynchronous, decoupled services | Synchronous (blocking, tightly coupled) |
| **Scaling** | Horizontal (stateless) | Cost-effective, fault-tolerant | Vertical scaling (expensive, limited) |

---

## 11. Summary

Amazon's e-commerce platform combines a PostgreSQL-based transactional core for orders and user data with Redis caching for sub-millisecond inventory checks. Elasticsearch powers full-text search across 500M products with relevance ranking and faceted filtering. Payment processing via PCI-compliant third-party gateways (Stripe) ensures security without handling sensitive card data. Cassandra stores 2B reviews for time-series analytics and high write throughput. A multi-region active-active deployment with health-check-driven failover achieves 99.95% availability. Kafka-based event streaming enables asynchronous order fulfillment and inventory synchronization. CloudFront CDN serves 50PB of product images/videos with 90% cache hit ratio, reducing origin bandwidth. Comprehensive monitoring via OpenTelemetry and Prometheus with structured logging enables rapid incident detection and response.

---

## 12. References

- Amazon System Design Papers: https://www.allthingsdistributed.com/
- "Designing Data-Intensive Applications" - Martin Kleppmann (Chapters 6-7)
- Stripe Payment Processing Guide: https://stripe.com/docs/payments
- Elasticsearch Best Practices: https://www.elastic.co/guide/
- PostgreSQL Replication & HA: Official documentation
- "High Scalability" blog: Real-world case studies
- Kafka in Action: Streaming data pipelines
- AWS Architecture Center: Multi-region patterns
