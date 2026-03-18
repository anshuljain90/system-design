# System Design: Shopify (Multi-Tenant E-Commerce Platform)

## 1. Requirements Clarification

### Functional Requirements (FRs)
- Multi-tenant store management (10M+ merchants)
- Store customization: themes, products, collections
- Product catalog management with variants
- Shopping cart and checkout (on merchant's storefront)
- Order management and fulfillment tracking
- Payment processing (accept multiple gateways)
- Inventory management (per location/warehouse)
- Customer accounts and authentication (per store)
- Admin dashboard for merchants
- API for custom integrations
- App marketplace (third-party extensions)

### Non-Functional Requirements (NFRs)
- **Availability**: 99.99% uptime (4 nines)
- **Latency**: Storefront page load < 2s, API < 500ms, checkout < 3s
- **Scalability**: 10M merchants, 100M shoppers, 1M concurrent checkout flows
- **Consistency**: Strong consistency for orders/inventory, eventual for reviews
- **Throughput**: 500K RPS across all storefronts
- **Isolation**: Complete data isolation between merchants (no data leak)
- **Customization**: Flexible theming, custom CSS/JS, apps integration

### Out of Scope
- Payment settlement/reconciliation (PCI-compliant third-party)
- Shipping label generation (carrier integration)
- Email/SMS marketing tools
- Advanced analytics (separate service)
- Fraud detection (delegated)
- Blockchain/NFT integrations

---

## 2. Back-of-the-Envelope Estimation

### Scale & Traffic
- **Merchants**: 10M (average store 100K visitors/month)
- **Shoppers (DAU)**: 500M globally
- **Concurrent users (peak)**: 100M (Black Friday)
- **Requests Per Second (RPS)**:
  - Storefront page views: 200K RPS
  - Cart operations: 50K RPS
  - Checkout: 30K RPS
  - Admin API: 50K RPS
  - App API calls: 100K RPS
  - Search: 30K RPS
  - **Total: ~500K RPS**

### Storage Estimation

| Component | Quantity | Size | Total |
|-----------|----------|------|-------|
| Merchants | 10M merchants | 100KB profile | 1TB |
| Products | 5B products (avg 500/merchant) | 50KB | 250TB |
| Orders (lifetime) | 10B orders | 10KB | 100TB |
| Order Items | 10B orders × 2.5 items | 5KB | 50TB |
| Customers | 500M unique customers | 5KB | 2.5TB |
| Inventory | 5B product variants | 1KB | 5TB |
| Fulfillments | 10B orders | 5KB | 50TB |
| Themes/Assets | 10M merchants × avg 100MB | 100MB | 1PB |
| **Total Database** | — | — | **~500TB** |
| **Object Storage** | — | — | **~1PB** |
| **Cache** | — | — | **500GB** |

### Bandwidth Estimation
- **Storefront theme assets**: 500M daily visitors × 2MB = 1 Exabyte/day (CDN mitigates)
  - With 95% CDN cache: 50 Exabytes/day egress from origin
- **API responses**: 500K RPS × 50KB = 25 Gbps
- **Product image delivery**: 200K RPS × 500KB = 100 Gbps
- **Total**: ~200 Gbps baseline, 500 Gbps peak (with CDN)

### Computation & Processing
- **Background jobs**: Order processing, inventory sync, app execution
- **Webhook delivery**: 1B webhooks/day to third-party apps
- **Full-text search indexing**: 5B products indexed

---

## 3. API Design

### REST Endpoints

#### Merchant Admin API

```
POST /admin/api/2024-01/stores
- Create storefront
- Request: { name, domain, currency, timezone }
- Response: { store_id, api_key, api_secret }

POST /admin/api/2024-01/products
- Create product
- Request: {
    title, description, vendor, product_type,
    variants: [{ title, sku, price, quantity }],
    images: [{ url, alt }],
    collections: [{ id }]
  }
- Response: { product_id, created_at }

PUT /admin/api/2024-01/products/:id
- Update product

DELETE /admin/api/2024-01/products/:id
- Delete product

GET /admin/api/2024-01/products?limit=50&cursor=xxx
- List products with pagination

POST /admin/api/2024-01/locations
- Create warehouse/location
- Request: { name, address, inventory }
- Response: { location_id }

POST /admin/api/2024-01/inventory/adjustments
- Adjust stock
- Request: { product_variant_id, location_id, quantity_delta }
- Response: { new_quantity }

GET /admin/api/2024-01/orders
- List orders
- Response: { orders: [...], next_cursor }

POST /admin/api/2024-01/orders/:id/fulfillments
- Fulfill order
- Request: { line_items: [{id, quantity}], tracking_info }
- Response: { fulfillment_id, status }

GET /admin/api/2024-01/dashboard/analytics
- Merchant dashboard metrics
- Response: {
    total_sales, orders_count, conversion_rate,
    top_products, traffic_sources
  }
```

#### Storefront API (Public)

```
GET /api/store/products
- List products (paginated, with filtering)
- Query: category, price_min, price_max, search, sort
- Response: {
    products: [{
      id, title, price, image_url, rating,
      variants: [{ id, title, price, available }]
    }],
    total_count, next_cursor
  }

GET /api/store/products/:id
- Product detail
- Response: {
    id, title, description, price, images,
    variants: [...], reviews: [...],
    recommendations: [...]
  }

POST /api/store/cart
- Create cart
- Response: { cart_id, token }

GET /api/store/cart/:id
- Get cart
- Response: { items: [...], subtotal, taxes, total }

POST /api/store/cart/items
- Add to cart
- Request: { variant_id, quantity }
- Response: { cart_id, new_total }

POST /api/store/checkout
- Initiate checkout
- Request: {
    cart_id, email, shipping_address,
    billing_address, shipping_method
  }
- Response: {
    checkout_id, payment_methods,
    totals: { subtotal, shipping, taxes, total }
  }

POST /api/store/checkout/complete
- Complete checkout / create order
- Request: { checkout_id, payment_token }
- Response: { order_id, confirmation_number }
```

#### Webhooks (Outbound)
```
POST {merchant_webhook_url}
- Event: order.created
  {
    id, order_number, email, total_price,
    line_items: [{...}], shipping_address
  }

- Event: order.updated
- Event: product.created, product.updated, product.deleted
- Event: inventory.updated
- Event: payment.success, payment.failed
- Event: fulfillment.updated

Retry: exponential backoff (1s, 10s, 100s, 1000s)
Signature: HMAC-SHA256 header for verification
```

---

## 4. Data Model / Schema Design

### Database Choice
- **Tenant Database**: PostgreSQL (per-merchant isolation)
- **Shared Metadata**: PostgreSQL (merchants, themes, apps)
- **Orders**: PostgreSQL (strong consistency, ACID)
- **Product Search**: Elasticsearch (full-text across merchant stores)
- **Cache**: Redis (per-merchant namespaced)
- **Session Store**: Redis (cart, checkout sessions)
- **Time-Series**: TimescaleDB (analytics events)
- **Object Storage**: S3 (product images, theme assets)

### Schema Design (Per-Merchant Database)

#### Merchants Table (Shared)
```sql
CREATE TABLE merchants (
  id BIGINT PRIMARY KEY,
  store_name VARCHAR(255) NOT NULL,
  store_domain VARCHAR(255) UNIQUE,
  email VARCHAR(255),
  subscription_tier VARCHAR(50),
  database_url TEXT ENCRYPTED,  -- Encrypted connection string
  created_at TIMESTAMP,
  INDEX idx_domain(store_domain)
);
```

#### Products Table (Per-Merchant DB)
```sql
CREATE TABLE products (
  id BIGINT PRIMARY KEY,
  title VARCHAR(500) NOT NULL,
  description TEXT,
  vendor VARCHAR(255),
  product_type VARCHAR(255),
  status VARCHAR(50) DEFAULT 'active',
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  collection_ids BIGINT[],  -- Array of collection IDs
  INDEX idx_status(status),
  INDEX idx_created_at(created_at DESC)
);
```

#### Product_Variants Table (Per-Merchant DB)
```sql
CREATE TABLE product_variants (
  id BIGINT PRIMARY KEY,
  product_id BIGINT NOT NULL,
  title VARCHAR(255),
  sku VARCHAR(255) UNIQUE,
  price DECIMAL(10,2),
  cost DECIMAL(10,2),
  weight FLOAT,
  created_at TIMESTAMP,
  FOREIGN KEY (product_id) REFERENCES products(id),
  INDEX idx_product_id(product_id),
  INDEX idx_sku(sku)
);
```

#### Inventory Table (Per-Merchant DB)
```sql
CREATE TABLE inventory_levels (
  id BIGINT PRIMARY KEY,
  product_variant_id BIGINT NOT NULL,
  location_id BIGINT,
  quantity INT NOT NULL,
  reserved INT DEFAULT 0,
  available INT GENERATED ALWAYS AS (quantity - reserved),
  updated_at TIMESTAMP,
  FOREIGN KEY (product_variant_id) REFERENCES product_variants(id),
  UNIQUE(product_variant_id, location_id),
  INDEX idx_variant(product_variant_id),
  INDEX idx_available(available)
);
```

#### Orders Table (Per-Merchant DB)
```sql
CREATE TABLE orders (
  id BIGINT PRIMARY KEY,
  order_number VARCHAR(50) UNIQUE,
  customer_id BIGINT,
  status VARCHAR(50),
  financial_status VARCHAR(50),
  fulfillment_status VARCHAR(50),
  subtotal_price DECIMAL(10,2),
  total_tax DECIMAL(10,2),
  total_shipping DECIMAL(10,2),
  total_price DECIMAL(10,2),
  email VARCHAR(255),
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  INDEX idx_customer(customer_id),
  INDEX idx_status(status),
  INDEX idx_created_at(created_at DESC)
);
```

#### Order_Line_Items Table (Per-Merchant DB)
```sql
CREATE TABLE order_line_items (
  id BIGINT PRIMARY KEY,
  order_id BIGINT NOT NULL,
  product_variant_id BIGINT,
  quantity INT,
  price DECIMAL(10,2),
  sku VARCHAR(255),
  fulfillment_status VARCHAR(50),
  FOREIGN KEY (order_id) REFERENCES orders(id),
  INDEX idx_order(order_id)
);
```

#### Customers Table (Per-Merchant DB)
```sql
CREATE TABLE customers (
  id BIGINT PRIMARY KEY,
  email VARCHAR(255),
  password_hash VARCHAR(255),
  first_name VARCHAR(255),
  last_name VARCHAR(255),
  phone VARCHAR(20),
  default_address_id BIGINT,
  created_at TIMESTAMP,
  last_login_at TIMESTAMP,
  UNIQUE(email),
  INDEX idx_email(email)
);
```

#### Fulfillments Table (Per-Merchant DB)
```sql
CREATE TABLE fulfillments (
  id BIGINT PRIMARY KEY,
  order_id BIGINT NOT NULL,
  status VARCHAR(50),
  tracking_number VARCHAR(100),
  carrier VARCHAR(100),
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  line_items BIGINT[],  -- fulfilled line item IDs
  FOREIGN KEY (order_id) REFERENCES orders(id),
  INDEX idx_order(order_id)
);
```

#### Collections Table (Per-Merchant DB)
```sql
CREATE TABLE collections (
  id BIGINT PRIMARY KEY,
  title VARCHAR(255),
  handle VARCHAR(255) UNIQUE,
  description TEXT,
  created_at TIMESTAMP,
  INDEX idx_handle(handle)
);
```

#### Themes & Assets (Per-Merchant DB + S3)
```sql
CREATE TABLE themes (
  id BIGINT PRIMARY KEY,
  merchant_id BIGINT,
  name VARCHAR(255),
  template_type VARCHAR(50),
  css_customizations TEXT,
  liquid_template TEXT,
  is_active BOOLEAN,
  created_at TIMESTAMP
);

-- Product images, theme assets stored in S3
-- s3://merchant-assets/{merchant_id}/products/{product_id}/{image_id}
-- s3://merchant-assets/{merchant_id}/themes/{theme_id}/assets/...
```

#### Analytics Events Table (TimescaleDB)
```sql
CREATE TABLE analytics_events (
  time TIMESTAMP NOT NULL,
  merchant_id BIGINT,
  event_type VARCHAR(50),
  user_id BIGINT,
  product_id BIGINT,
  order_id BIGINT,
  properties JSONB,
  PRIMARY KEY (time, merchant_id, event_type)
) PARTITION BY RANGE (time);

SELECT create_hypertable('analytics_events', 'time');
SELECT add_retention_policy('analytics_events', INTERVAL '2 years');
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌─────────────────────────────────────────────────────────────┐
│                    CLIENT LAYER                              │
│  (Shopper storefront, Merchant admin, Mobile app)            │
└────────────────┬──────────────────────────────────────────┬─┘
                 │ HTTPS                                    │
         ┌───────▼────────┐                        ┌────────▼──────┐
         │ Storefront CDN │                        │  API Gateway  │
         │ (CloudFront)   │                        │  (AWS ALB +   │
         │ - Themes       │                        │   Kong)       │
         │ - Images       │                        │ Auth, Rate    │
         │ - CSS/JS       │                        │ Limiting      │
         └────────────────┘                        └────────┬──────┘
                                                           │
        ┌──────────────────┬─────────────────────────────┬──────────┐
        │                  │                             │          │
    ┌───▼──────┐      ┌────▼──────┐            ┌────────▼──┐   ┌──▼──┐
    │Storefront│      │   Admin    │            │  Checkout │   │Search
    │Service   │      │   Service  │            │  Service  │   │(ES) │
    │(50 svcs) │      │ (50 svcs)  │            │(40 svcs)  │   └──┬──┘
    └───┬──────┘      └────┬───────┘            └────────┬──┘      │
        │                  │                            │          │
        └──────────┬───────┴────────────┬────────────────┘          │
                   │                    │                           │
            ┌──────▼──────┐    ┌────────▼──────┐                   │
            │ Tenant DB   │    │ Shared Metadata
            │ (Per-merchant)   │ DB (Merchants,│
            │ Horizontal      │ Themes, Apps) │
            │ Sharding by     │               │
            │ merchant_id     │ PostgreSQL    │
            │                 │               │
            │ PostgreSQL      │               │
            │ (500+ instances)│               │
            └─────┬──────────┘  └─────┬──────┘
                  │                   │
                  │        ┌──────────┘
                  │        │
            ┌─────▼────────▼──────┐
            │ Cache (Redis)       │
            │ - Namespaced by     │
            │   merchant_id       │
            │ - Product cache     │
            │ - Cart sessions     │
            │ - User sessions     │
            │ Cluster: 100 nodes  │
            └─────────────────────┘

Additional Services:
┌──────────────────────────────────────────────────────────────┐
│  Webhook Dispatcher   │   App Server        │  Background    │
│  (Outbound events     │   (Host third-party │  Job Queue     │
│   to merchants' apps) │    app code)        │  (Inventory    │
│                       │                     │   sync, order  │
│                       │                     │   processing)  │
└──────────────────────────────────────────────────────────────┘

Object Storage:
┌──────────────────────────────────────────────────────────────┐
│  S3 (Multi-region)                                            │
│  - Product images: s3://shopify-products/{merchant_id}/...   │
│  - Theme assets: s3://shopify-themes/{theme_id}/...          │
│  - Backups: s3://shopify-backups/{merchant_id}/...           │
└──────────────────────────────────────────────────────────────┘
```

### Component Table

| Component | Technology | Purpose | Scale |
|-----------|-----------|---------|-------|
| Storefront Service | Node.js/Go | Theme rendering, product display | 100-150 instances |
| Admin Service | Node.js/React | Merchant dashboard, inventory mgmt | 50-100 instances |
| Checkout Service | Java/Go | Payment, order creation (critical path) | 80-100 instances |
| Search Service | Elasticsearch | Full-text search across stores | 20-node cluster |
| Tenant Database | PostgreSQL | Per-merchant isolated databases | 500+ instances (sharded) |
| Shared Metadata DB | PostgreSQL | Merchants, apps, themes (shared) | 10-node cluster |
| Cache | Redis Cluster | Per-merchant namespaced cache | 100 nodes, 500GB |
| Session Store | Redis | Cart sessions, customer auth | 20 nodes |
| App Server | Kubernetes | Host third-party apps safely | 1000+ pods |
| Webhook Dispatcher | Go + Kafka | Deliver webhooks to merchant apps | 50-100 instances |
| Background Jobs | Celery/RQ | Async processing (inventory, analytics) | 100+ workers |
| Analytics | TimescaleDB | Event tracking and analytics | 5-node cluster |
| CDN | CloudFront | Theme assets, product images | 200+ edge locations |
| Object Storage | S3 | Images, theme assets, backups | Multi-region |

### Core Workflow with Sequence Diagram

```mermaid
sequenceDiagram
    participant Shopper as Shopper
    participant Storefront as Storefront Service
    participant Cache as Redis Cache
    participant TenantDB as Tenant DB
    participant Checkout as Checkout Service
    participant Payment as Payment Gateway
    participant Webhook as Webhook Dispatcher
    participant MerchantApp as Merchant App

    Shopper->>Storefront: Browse product
    Storefront->>Cache: GET product:{product_id} [merchant_id]
    alt Cache Hit (namespaced)
        Cache-->>Storefront: Product data
    else Cache Miss
        Storefront->>TenantDB: SELECT * FROM products
        TenantDB-->>Storefront: Product details
        Storefront->>Cache: SET product:{id} (namespaced)
    end
    Storefront-->>Shopper: Render product page

    Shopper->>Storefront: Add to cart
    Storefront->>Cache: GET cart:{session_id}
    alt Cart exists
        Cache-->>Storefront: Current cart
    else New cart
        Storefront->>Cache: SET cart:{session_id} (new)
    end
    Storefront->>TenantDB: INSERT INTO inventory_levels SET reserved++
    Storefront->>Cache: INCR cart_total
    Storefront-->>Shopper: Item added

    Shopper->>Checkout: Proceed to checkout
    Checkout->>Cache: GET cart:{session_id}
    Cache-->>Checkout: Cart items
    Checkout->>TenantDB: Verify inventory (locked row)
    Checkout->>Payment: Process payment (tokenized)
    Payment-->>Checkout: { transaction_id, status: success }

    Checkout->>TenantDB: BEGIN TRANSACTION
    Checkout->>TenantDB: INSERT INTO orders
    Checkout->>TenantDB: INSERT INTO order_line_items
    Checkout->>TenantDB: UPDATE inventory_levels SET quantity--, reserved--
    Checkout->>TenantDB: COMMIT
    TenantDB-->>Checkout: Order created

    Checkout->>Cache: DEL cart:{session_id}
    Checkout-->>Shopper: Order confirmed

    par Async Processing
        Webhook->>TenantDB: Consume order.created event
        TenantDB->>Webhook: Order data
        Webhook->>MerchantApp: POST webhook { order_id, items, customer }
        MerchantApp-->>Webhook: 200 OK (retry if fail)
    and
        Webhook->>Cache: Invalidate product cache (inventory changed)
    and
        BackgroundJob->>TenantDB: Send order confirmation email
    end
```

### Core Workflow - Step by Step

1. **Store Setup**
   - Merchant signs up → creates store in shared DB
   - Assigned unique store_id and database instance
   - PostgreSQL connection string encrypted and stored
   - Redis namespace created: {store_id}:*
   - S3 bucket created: shopify-{store_id}

2. **Storefront Rendering**
   - Shopper visits merchant's custom domain
   - Domain routing via Route 53 → Storefront Service
   - Service loads merchant's theme from S3 cache
   - Renders theme with Liquid template engine
   - Products fetched from Redis (cache) or tenant DB
   - Images served via CloudFront CDN (95% cache hit)

3. **Product Discovery**
   - Search query goes to Elasticsearch
   - ES indexes all merchants' products (per-merchant shard)
   - Results filtered to querying merchant's catalog
   - Faceted search returns categories, price ranges, brands
   - Results cached in Redis for 1 hour

4. **Cart Management**
   - Cart stored in Redis with session ID
   - Per-item storage: {store_id}:cart:{session_id}:items
   - Inventory reserved (marked as reserved in DB)
   - TTL: 30 days (abandoned carts cleanup)
   - On checkout, inventory committed

5. **Checkout & Payment**
   - Checkout Service validates cart, calculates taxes/shipping
   - Payment token sent to PCI-compliant gateway (Stripe, etc.)
   - Order created in tenant DB within ACID transaction
   - Inventory quantity decremented, reserved released
   - Cart session deleted
   - Order confirmation email queued

6. **Webhook Dispatch**
   - order.created event published
   - Webhook Dispatcher retrieves merchant's registered webhooks
   - Delivers JSON payload with retry logic (exponential backoff)
   - Merchant app can process (e.g., fulfill orders in ERP)
   - 1B webhooks/day distributed across workers

7. **Analytics & Reporting**
   - Events logged to TimescaleDB (product views, conversions)
   - Analytics service aggregates metrics
   - Merchant dashboard queries cached results
   - Custom reports via API

---

## 6. Deep Dive

### 6.1 Tenant Isolation & Data Security

#### Problem
- 10M merchants' data must be completely isolated
- No data leakage between stores
- Strong guarantee of privacy/compliance
- Multi-tenant efficiency without security compromise

#### Trade-offs

| Approach | Pros | Cons |
|----------|------|------|
| **Separate DB per merchant** | Perfect isolation, easy backups | 10M PostgreSQL instances (impossible) |
| **Shared DB with row-level security** | Single DB, efficient | RLS bugs = data leak, performance issues |
| **Logical isolation (schema per merchant)** | Decent isolation, manageable | Query routing complexity |
| **Horizontal sharding with logical isolation** (chosen) | Good isolation, scalable, operationally feasible | Complex routing logic |

#### Implementation
```
Sharding Strategy:

1. Shard Assignment:
   merchant_shard = hash(merchant_id) % 500
   Each shard = separate PostgreSQL instance
   Shard 0: merchants 0, 500, 1000, ...
   Shard 1: merchants 1, 501, 1001, ...

2. Connection Routing:
   API layer determines shard via merchant_id
   Uses dedicated connection pool per shard

   Example:
   POST /admin/products
   merchant_id from auth token → hash → shard_id
   router.get_connection(shard_id) → PostgreSQL

3. Application-Level Isolation:
   Every query includes WHERE merchant_id = ?
   Index on merchant_id for fast filtering
   Prepared statements prevent SQL injection

4. Schema per Shard:
   All merchants on shard 0 share tables
   But rows filtered by merchant_id column

   CREATE TABLE products (
     id BIGINT,
     merchant_id BIGINT,
     title VARCHAR(500),
     PRIMARY KEY (merchant_id, id),
     INDEX idx_merchant(merchant_id)
   );

5. Audit & Compliance:
   Audit log: merchant_id, user_id, action, timestamp
   Regular scans: ensure no cross-merchant queries
   Automated tests: verify isolation
   Penetration testing: attempt data leakage

6. Cache Isolation:
   Redis keys namespaced by merchant_id

   Key pattern: {merchant_id}:product:{product_id}

   Cache invalidation:
     Delete all keys matching pattern
     Use Redis SCAN + DEL (safe for large datasets)
```

---

### 6.2 Horizontal Sharding & Scaling

#### Problem
- 10M merchants × 500 products avg = 5B products total
- Single database can't handle 5B rows + 50K RPS
- Need to scale writes and reads

#### Trade-offs

| Approach | Pros | Cons |
|----------|------|------|
| **Vertical scaling** | Simple | Expensive, limited (max 2TB RAM, 10K connections) |
| **Horizontal sharding** (chosen) | Linear scaling, cost-effective | Complex routing, resharding pain |
| **Distributed SQL (CockroachDB)** | Transparent sharding | Cost higher, less mature |

#### Implementation
```
Sharding Scheme:

Shard Placement:
  500 shards across 100 PostgreSQL clusters
  Each cluster: 5 shards (high-availability setup)
  Each shard: 3-node replica set (primary + 2 secondaries)

Merchant to Shard Mapping:
  merchant_shard = hash(merchant_id) % 500

  Example:
  Merchant ID 12345 → hash = 0x3FA4B2C1 → 0x3FA4B2C1 % 500 = 177
  Merchant 12345 routed to Shard 177

Shard Directory:
  Cache in Redis: shard:{merchant_id} → shard_number
  TTL: 1 day (merchants rarely move shards)
  On miss, query metadata DB

Resharding (Growing shards):
  When shard reaches 100GB:
    1. Create new shard (split existing range)
    2. Dual-write phase (write to both shards)
    3. Backfill existing data
    4. Switch reads to new shard
    5. Eventually cut-over (5% traffic cutoff)
    6. Cleanup old data

  Downtime: < 100ms (atomic switch)

Data Distribution:
  Current: 500 shards × ~10M merchants = 20K merchants/shard avg
  Each shard: ~10M products, ~20M orders
  Handles: 50-100 RPS per shard (distributed load)
```

---

### 6.3 Third-Party App Isolation & Execution

#### Problem
- Host 100K+ third-party apps in marketplace
- Apps must run merchant code safely (no data access to other stores)
- Prevent resource hogging (CPU, memory, network)
- Enable monetization (revenue share)

#### Trade-offs

| Approach | Pros | Cons |
|----------|------|------|
| **Direct execution (in-process)** | Fast, simple | Security risk, one app crash = whole system down |
| **Isolated VMs per app** | Strong isolation | Slow startup, heavy resource usage |
| **Kubernetes pods + network policies** (chosen) | Good isolation, scalable, cost-effective | Complexity, pod overhead |
| **Serverless (AWS Lambda)** | Managed, scales | Vendor lock-in, cold start latency |

#### Implementation
```
App Sandbox Architecture:

Deployment:
  Docker image per app version
  Built from app's source (validated)
  Scanned for malware/vulnerabilities
  Stored in private ECR registry

Kubernetes Pod Configuration:
  - Resource limits: 512MB RAM, 0.5 CPU
  - Network policy: only outbound to Shopify API
  - Read-only root filesystem
  - No privileged mode
  - No host mount access
  - Limited syscalls (via seccomp)

Pod Lifetime:
  - Pod per app per merchant
  - Reused across requests (no cold start)
  - Scaled: 2-5 replicas per app (load balanced)
  - Evicted if idle > 1 hour

API Access:
  Apps call Shopify API via signed tokens
  Token scoped to: specific merchant + scopes
  Rate limited: 100 req/min per app
  All API calls logged for audit

Data Access:
  App only sees merchant's own data
  Row-level access control enforced
  Example: app cannot query other merchants' orders

Webhook Execution:
  Webhooks trigger app code in pod
  Request payload: order, product, etc.
  Response: 200 OK or retry
  Timeout: 30 seconds (hard limit)

Monitoring:
  Resource usage: CPU, memory, network
  Error tracking: exceptions, timeouts
  Billing: tracked per merchant (revenue share)

Cost Model:
  Shopify charges merchant per app per month
  Revenue share: 70% to developer, 30% to Shopify
  Metering: based on API calls, compute hours
```

---

## 7. Scalability & Performance

### API Layer Scaling
```
Storefront Service:
  - 200K RPS load
  - 150 instances × 1300 req/instance/sec each
  - Auto-scale: trigger at P99 latency > 1s
  - Horizontal: add instances instantly

Admin Service:
  - 50K RPS load
  - Separated from storefront (different tier)
  - 50-100 instances
  - Rate limiting per merchant (prevent abuse)

Database Sharding:
  - 500 shards across clusters
  - Each shard handles ~100 RPS
  - Replication: read-heavy queries on secondaries
  - Prepared statements: prevent query planning overhead
```

### Cache Scaling
```
Redis Cluster:
  - 100 nodes (consistent hashing)
  - 5GB per node = 500GB total
  - Hit ratio: 90% (products, carts, sessions)
  - Effective latency: 0.9 × 1ms + 0.1 × 50ms = 5.9ms

Invalidation Strategy:
  - Product update → invalidate cache key
  - Batch updates: use Lua scripts to invalidate multiple keys atomically
```

### Search Scaling
```
Elasticsearch Cluster:
  - 20 data nodes + 3 master nodes
  - Index per merchant (10M merchants)
  - Sharding: per-node index distribution
  - Query: fan-out to all merchant indexes
  - Performance: P95 < 200ms (90% cache hit)
```

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios

| Scenario | Impact | Mitigation |
|----------|--------|-----------|
| **Shard down** | 1/500 merchants affected | Failover to replica (30s), read-only cache |
| **Entire cluster down** | 5 shards down (100K merchants) | Failover to another cluster, restore from backup |
| **Cache node down** | Cache misses for affected merchants | Fallback to DB, failover within cluster |
| **Storefront service down** | 1/150 requests fail | Health check, reroute to healthy nodes |
| **Payment gateway timeout** | Checkout hangs | Circuit breaker, show error to user |

### Durability
```
Database Replication:
  - Synchronous: 2 nodes must ack write
  - RPO: 0 (no data loss)
  - RTO: 30 seconds (failover)

Backups:
  - Continuous WAL archival to S3
  - Daily snapshots (full backup)
  - Point-in-time recovery: up to 30 days back
  - Cross-region replication (disaster recovery)
```

### Availability
```
Target: 99.99% (4 minutes/month downtime)

Per-Component:
  - Storefront: 99.99% (100 instances, failover < 10s)
  - Database: 99.95% (replication, 3 nodes)
  - Cache: 99.9% (Redis cluster with failover)
  - Payment: 99.99% (third-party SLA)
  - Overall: 99.99% (with redundancy)
```

---

## 9. Monitoring & Observability

### Key Metrics

| Metric | Target | Tool | Alert |
|--------|--------|------|-------|
| **Storefront Latency (P99)** | < 2s | Prometheus | > 5s |
| **Checkout Latency (P99)** | < 3s | New Relic APM | > 8s |
| **API Error Rate** | < 0.01% | Application logs | > 0.1% |
| **Shard Replication Lag** | < 100ms | PG metrics | > 1s |
| **Cache Hit Ratio** | > 90% | Redis INFO | < 85% |
| **Payment Success Rate** | > 99.5% | Stripe webhooks | < 99% |
| **Database Query Latency (P99)** | < 100ms | Slow query log | > 500ms |
| **Webhook Delivery Success** | > 99% | Event metrics | < 95% |

---

## 10. Trade-offs & Alternatives

### Decision Summary Table

| Decision | Choice | Rationale | Alternative |
|----------|--------|-----------|-------------|
| **Multi-tenancy Model** | Logical + horizontal sharding | Scalable, cost-effective, reasonable isolation | DB per merchant (doesn't scale), shared DB (isolation weak) |
| **Database** | PostgreSQL + sharding | ACID, strong consistency, mature | CockroachDB (higher cost), MongoDB (eventual consistency) |
| **Caching** | Redis (per-merchant namespaced) | Sub-ms latency, clustering, simple operations | Memcached (no clustering), DynamoDB (eventual consistency) |
| **App Execution** | Kubernetes pods | Good isolation, resource limits, scalable | Lambdas (vendor lock-in), direct execution (security risk) |
| **Search** | Elasticsearch | Full-text, faceting, scaling | Solr (older), Algolia (cost) |
| **CDN** | CloudFront | Cost-effective, global, easy setup | Akamai (higher cost), self-managed (complexity) |

---

## 11. Summary

Shopify's multi-tenant platform isolates 10M merchants using horizontal sharding across 500 PostgreSQL shards, with each merchant's data completely isolated at the row level. Storefront rendering leverages CloudFront CDN for theme assets with 95% cache hit ratio, while Elasticsearch powers full-text search across all merchant catalogs. Checkout service handles 30K RPS with ACID transaction guarantees, atomic inventory reservations, and PCI-compliant payment processing via third-party gateways. A 100-node Redis cluster with per-merchant namespacing provides sub-millisecond caching for products, carts, and sessions. Third-party apps run safely in Kubernetes pods with resource limits, network policies, and strict API scoping to prevent data access beyond their assigned merchant. Webhook dispatcher delivers 1B events/day to merchant apps with exponential retry. Multi-region failover and continuous backups target 99.99% availability.

---

## 12. References

- Shopify Architecture Blog: https://shopify.engineering/
- "Building Shopify's Resilient Infrastructure" - blog post
- PostgreSQL Sharding Patterns: https://wiki.postgresql.org/wiki/
- Kubernetes Security Best Practices: Official docs
- Elasticsearch Multi-Tenancy: Case studies
- "Designing Data-Intensive Applications" - Martin Kleppmann
- Redis Cluster: Official documentation
- High Scalability: Case studies on Shopify and similar platforms
- CQRS and Event Sourcing for multi-tenant systems
