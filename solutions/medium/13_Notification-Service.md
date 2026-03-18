# System Design: Notification Service (Push, SMS, Email)

## 1. Requirements Clarification

### Functional Requirements (FRs)
1. Send push notifications (iOS, Android, Web)
2. Send SMS messages via multiple providers
3. Send email with templates and attachments
4. Support batch notification sending
5. Schedule notifications (one-time or recurring)
6. Track notification delivery status (sent, delivered, read, bounced)
7. Handle unsubscription and preference management
8. Support different notification priorities (critical, high, normal, low)
9. A/B testing for notification content
10. Rich notifications with actions and deep links

### Non-Functional Requirements (NFRs)
1. **Latency**: Push notification sent < 5s P99, Email < 10s, SMS < 3s
2. **Availability**: 99.99% uptime
3. **Throughput**: 10 million notifications/day = 115 RPS average, 500 RPS peak
4. **Reliability**: At-least-once delivery guarantee
5. **Scalability**: Handle traffic spikes (10x)
6. **Cost**: Optimize for multi-provider redundancy without excessive cost
7. **Compliance**: GDPR, CAN-SPAM, TCPA (SMS) regulations
8. **Retry Logic**: Exponential backoff with configurable max retries

### Out of Scope
- In-app messaging (handled by client)
- WhatsApp/Telegram integration
- Rich media in SMS (MMS)
- Advanced ML-based optimization of delivery time
- Custom SMS carrier selection per user

---

## 2. Back-of-the-Envelope Estimation

### Scale Metrics
- **Total Users**: 100 million (mobile app)
- **Active Users**: 50 million
- **Notifications/Day**: 10 million (1 per user every 10 days avg)
- **Notifications/Second**:
  - Average: 10M / 86,400 ≈ 115 RPS
  - Peak (marketing campaign): 500 RPS
  - Burst (emergency alert): 1000 RPS

### Breakdown by Channel
- **Push Notifications**: 70% = 7M/day, 81 RPS avg
- **Email**: 25% = 2.5M/day, 29 RPS avg
- **SMS**: 5% = 500k/day, 6 RPS avg

### Storage Estimation

**Notification Log** (1-year retention):
- 10M notifications/day × 365 days = 3.65B notifications
- Per record: 1 KB (user_id, type, content_hash, timestamp, status)
- Total: 3.65B × 1 KB = 3.65 TB
- With replication (3x): ~11 TB

**Delivery Events** (delivery attempts, reads, clicks):
- 10M notifications × 3 events (sent, delivered, read) = 30M events/day
- Per event: 500 bytes
- 30M × 500 bytes × 365 = 5.5 TB (1 year)
- With replication: ~16.5 TB

**Template Storage**:
- 10,000 templates × 50 KB = 500 MB

**Total Persistent Storage**: ~30 TB

### Bandwidth Estimation

**Push Notification Upload** (to providers):
- 7M/day × 2 KB (JSON payload) = 14 GB/day = 162 KB/s

**Email Transmission**:
- 2.5M/day × 100 KB (with body, headers) = 250 GB/day = 2.9 MB/s

**SMS Transmission**:
- 500k/day × 300 bytes = 150 MB/day = 1.7 KB/s

**Webhook Callbacks** (delivery status):
- 30M events/day × 1 KB = 30 GB/day = 350 KB/s

**Total**: ~4 MB/s average bandwidth

### Cache Requirements

**User Preferences** (notification settings):
- 50M active users × 2 KB = 100 GB

**Recent Notifications** (past 7 days for retry/dedup):
- 10M × 7 days × 1 KB = 70 GB

**Rate Limits** (per user/hour):
- 50M users × 100 bytes (rate data) = 5 GB

**Template Cache** (hot templates):
- 1000 hot templates × 50 KB = 50 GB

**Total Cache**: ~200-250 GB (Redis)

---

## 3. API Design

### REST Endpoints

#### Send Notification APIs
```
POST /api/v1/notifications/send
  Request: {
    user_ids: [123, 456],
    channels: ["push", "email", "sms"],
    template_id: "template_abc",
    variables: { name: "John", discount: "20%" },
    priority: "high",
    expires_at: "2026-03-17T20:00:00Z"
  }
  Response: {
    campaign_id: "camp_123",
    status: "queued",
    total_recipients: 2,
    created_at: "2026-03-17T14:23:45Z"
  }

POST /api/v1/notifications/send-batch
  Request: {
    notifications: [
      { user_id: 123, channels: [...], template_id: ... },
      { user_id: 456, channels: [...], template_id: ... }
    ]
  }
  Response: { batch_id, queued_count }
```

#### Schedule Notifications
```
POST /api/v1/notifications/schedule
  Request: {
    user_ids: [...],
    channels: [...],
    template_id: "...",
    schedule: {
      type: "once" | "recurring",
      send_at: "2026-03-20T10:00:00Z",  // for once
      cron: "0 10 * * *"  // for recurring (10 AM daily)
    }
  }
  Response: { scheduled_id, scheduled_at }
```

#### Template Management
```
POST /api/v1/templates
  Request: {
    name: "order_confirmation",
    channels: {
      push: { title: "Order #{{order_id}}", body: "Total: ${{total}}" },
      email: { subject: "...", html_body: "...", text_body: "..." },
      sms: { text: "Order confirmed. Track: {{tracking_url}}" }
    }
  }
  Response: { template_id, created_at }

GET /api/v1/templates/{template_id}
  Response: { template_id, name, channels, created_at }
```

#### Delivery Status & Analytics
```
GET /api/v1/notifications/{campaign_id}/status
  Response: {
    campaign_id,
    total_recipients: 100,
    sent: 95,
    delivered: 90,
    read: 75,
    clicked: 20,
    bounced: 5,
    failed: 0
  }

GET /api/v1/notifications/{notification_id}/events
  Response: {
    events: [
      { type: "sent", timestamp: "...", provider: "fcm" },
      { type: "delivered", timestamp: "...", device_type: "ios" },
      { type: "read", timestamp: "..." }
    ]
  }
```

#### User Preferences
```
GET /api/v1/users/{user_id}/notification-preferences
  Response: {
    user_id,
    channels: {
      push: { enabled: true, quiet_hours: "22:00-08:00" },
      email: { enabled: true, frequency: "daily_digest" },
      sms: { enabled: true, opt_in: true }
    },
    categories: {
      marketing: false,
      transactional: true,
      social: true
    }
  }

PUT /api/v1/users/{user_id}/notification-preferences
  Request: { channels: {...}, categories: {...} }
  Response: { updated_at }
```

#### Unsubscribe
```
POST /api/v1/unsubscribe
  Request: { email, notification_type }
  Response: { unsubscribed_at }
```

---

## 4. Data Model / Schema Design

### Database Choice Justification
- **Primary Store**: PostgreSQL for notifications, templates, delivery logs
- **Time-Series DB**: TimescaleDB for events and analytics
- **Cache**: Redis for user preferences, rate limits, deduplication
- **Message Queue**: Kafka for notifications to providers
- **Search**: Elasticsearch for notification history search

### Schema Design

#### Users Table
```sql
CREATE TABLE users (
  user_id BIGINT PRIMARY KEY,
  email VARCHAR(255) UNIQUE,
  phone_number VARCHAR(20) UNIQUE,
  device_tokens JSONB, -- [{ token, type: "ios"|"android"|"web", created_at }]
  locale VARCHAR(10) DEFAULT 'en-US',
  timezone VARCHAR(50) DEFAULT 'UTC',
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP
);

CREATE INDEX idx_users_email ON users(email);
```

#### Notification Preferences Table
```sql
CREATE TABLE notification_preferences (
  preference_id BIGINT PRIMARY KEY,
  user_id BIGINT NOT NULL UNIQUE REFERENCES users(user_id),
  push_enabled BOOLEAN DEFAULT true,
  push_quiet_start TIME,
  push_quiet_end TIME,
  email_enabled BOOLEAN DEFAULT true,
  email_frequency VARCHAR(50) DEFAULT 'real_time', -- real_time, hourly, daily, weekly
  sms_enabled BOOLEAN DEFAULT true,
  sms_opt_in BOOLEAN DEFAULT false, -- explicit TCPA opt-in
  categories JSONB, -- {marketing: false, transactional: true, social: true}
  unsubscribed_channels TEXT[], -- channels user has unsubscribed from
  updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_prefs_user ON notification_preferences(user_id);
```

#### Templates Table
```sql
CREATE TABLE notification_templates (
  template_id BIGINT PRIMARY KEY,
  tenant_id BIGINT, -- for multi-tenant support
  name VARCHAR(255) NOT NULL,
  category VARCHAR(100), -- marketing, transactional, social
  push_config JSONB, -- { title, body, deep_link, actions }
  email_config JSONB, -- { subject, html_body, text_body, from_name }
  sms_config JSONB, -- { text }
  variables JSONB, -- required variables schema
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP,
  created_by BIGINT,
  UNIQUE(tenant_id, name)
);

CREATE INDEX idx_templates_tenant ON notification_templates(tenant_id);
```

#### Notifications Table (Partitioned by Date)
```sql
CREATE TABLE notifications (
  notification_id BIGINT PRIMARY KEY,
  campaign_id VARCHAR(64),
  user_id BIGINT NOT NULL REFERENCES users(user_id),
  template_id BIGINT REFERENCES notification_templates(template_id),
  channel VARCHAR(20) NOT NULL, -- push, email, sms
  status VARCHAR(50) DEFAULT 'queued', -- queued, sent, delivered, read, bounced, failed
  provider VARCHAR(50), -- fcm, apns, sendgrid, twilio, etc.
  content JSONB,
  variables JSONB,
  priority VARCHAR(20) DEFAULT 'normal', -- critical, high, normal, low
  created_at TIMESTAMP NOT NULL,
  sent_at TIMESTAMP,
  delivered_at TIMESTAMP,
  expires_at TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(user_id),
  FOREIGN KEY (template_id) REFERENCES notification_templates(template_id)
) PARTITION BY RANGE (created_at);

CREATE TABLE notifications_2026_01 PARTITION OF notifications
  FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');

CREATE INDEX idx_notifications_campaign ON notifications(campaign_id);
CREATE INDEX idx_notifications_user_created ON notifications(user_id, created_at DESC);
CREATE INDEX idx_notifications_status ON notifications(status) WHERE status IN ('queued', 'sent');
```

#### Notification Events Table (TimescaleDB)
```sql
CREATE TABLE notification_events (
  event_id BIGINT PRIMARY KEY,
  notification_id BIGINT NOT NULL REFERENCES notifications(notification_id),
  user_id BIGINT NOT NULL,
  event_type VARCHAR(50), -- sent, delivered, read, clicked, bounced, failed, unsubscribed
  timestamp TIMESTAMP NOT NULL,
  metadata JSONB, -- provider response, device_type, ip, user_agent
  created_at TIMESTAMP DEFAULT NOW()
);

-- Convert to hypertable for time-series queries
SELECT create_hypertable('notification_events', 'timestamp', if_not_exists => TRUE);

CREATE INDEX idx_events_notification ON notification_events(notification_id);
CREATE INDEX idx_events_user ON notification_events(user_id, timestamp DESC);
```

#### Scheduled Notifications Table
```sql
CREATE TABLE scheduled_notifications (
  scheduled_id BIGINT PRIMARY KEY,
  template_id BIGINT NOT NULL REFERENCES notification_templates(template_id),
  user_ids BIGINT[], -- array of user IDs
  channels TEXT[], -- {push, email, sms}
  schedule_type VARCHAR(20), -- once, daily, weekly, monthly
  scheduled_time TIMESTAMP,
  cron_expression VARCHAR(100), -- for recurring
  status VARCHAR(20) DEFAULT 'scheduled', -- scheduled, sent, cancelled
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP,
  created_by BIGINT
);

CREATE INDEX idx_scheduled_time ON scheduled_notifications(scheduled_time) WHERE status = 'scheduled';
```

#### Provider Credentials Table
```sql
CREATE TABLE notification_providers (
  provider_id BIGINT PRIMARY KEY,
  tenant_id BIGINT,
  provider_name VARCHAR(50), -- fcm, apns, sendgrid, twilio, ses
  type VARCHAR(20), -- push, email, sms
  config JSONB, -- api_key, api_secret, region, etc. (encrypted at rest)
  is_active BOOLEAN DEFAULT true,
  priority INT DEFAULT 0, -- lower = higher priority (for fallback)
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP,
  UNIQUE(tenant_id, provider_name)
);

CREATE INDEX idx_providers_tenant ON notification_providers(tenant_id, is_active);
```

#### Deduplication Table
```sql
CREATE TABLE notification_dedup (
  dedup_key VARCHAR(256) PRIMARY KEY,
  notification_id BIGINT REFERENCES notifications(notification_id),
  created_at TIMESTAMP DEFAULT NOW(),
  expires_at TIMESTAMP -- TTL for cleanup
);

CREATE INDEX idx_dedup_expires ON notification_dedup(expires_at);
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌─────────────────────────────────────────────────────────────────┐
│                     CLIENT APPLICATIONS                          │
│           (Web, Mobile App, Backend Services)                    │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ▼
                ┌──────────────────────────┐
                │  Notification API        │
                │  (Authentication,        │
                │   Validation, Rate Limit)│
                └──────────────┬───────────┘
                               │
                ┌──────────────┴──────────────┐
                ▼                             ▼
        ┌─────────────────┐          ┌──────────────────┐
        │ Notification    │          │  Scheduler       │
        │ Service         │          │  (Cron Jobs)     │
        │ (Send, Batch)   │          │                  │
        └────────┬────────┘          └────────┬─────────┘
                 │                           │
                 └───────────────┬───────────┘
                                 ▼
                    ┌────────────────────────┐
                    │  Kafka Queue           │
                    │  (Topic: notifications)│
                    └────────────┬───────────┘
                                 │
         ┌───────────────────────┼───────────────────────┐
         │                       │                       │
         ▼                       ▼                       ▼
    ┌─────────────┐         ┌──────────┐         ┌──────────┐
    │ Push Handler│         │Email     │         │SMS       │
    │ (FCM, APNS) │         │Handler   │         │Handler   │
    │             │         │(SendGrid)│         │(Twilio)  │
    └──────┬──────┘         └────┬─────┘         └────┬─────┘
           │                     │                    │
           ▼                     ▼                    ▼
    ┌─────────────────────────────────────────────────┐
    │        Third-Party Providers                     │
    │  FCM, APNS, SendGrid, Twilio, AWS SES, Nexmo   │
    └─────────────────────────────────────────────────┘

    ┌─────────────────────────────────────────────────┐
    │         Data Layer                              │
    ├─────────────────────────────────────────────────┤
    │ • PostgreSQL (notifications, templates, prefs)  │
    │ • Redis (user prefs, rate limits, dedup cache)  │
    │ • TimescaleDB (events, analytics)               │
    │ • Elasticsearch (notification search)           │
    └─────────────────────────────────────────────────┘
```

### Component Table

| Component | Technology | Purpose | Instances |
|-----------|-----------|---------|-----------|
| **Notification API** | Express/Python | Request validation, auth | 20+ |
| **Notification Service** | Go | Core logic, dedup, retry | 30+ |
| **Scheduler** | Quartz, APScheduler | Cron job execution | 5+ (HA) |
| **Kafka Cluster** | Kafka | Event queue | 5+ brokers |
| **Push Handler** | Node.js | Send to FCM/APNS | 10+ |
| **Email Handler** | Python | Format and send email | 10+ |
| **SMS Handler** | Python | Send to Twilio/Nexmo | 5+ |
| **Database** | PostgreSQL (RDS) | Primary data store | Multi-AZ |
| **Cache** | Redis Cluster | Preferences, rate limits | 30+ nodes |
| **Time-Series DB** | TimescaleDB | Events, analytics | Multi-AZ |
| **Search** | Elasticsearch | Full-text search | 10-node cluster |
| **Monitoring** | Prometheus, Grafana | Metrics | Centralized |

### Core Workflow & Sequence Diagram

**Workflow: Send a Notification Campaign**

```mermaid
sequenceDiagram
    participant Client as Client<br/>(Backend Service)
    participant API as Notification<br/>API
    participant NotifSvc as Notification<br/>Service
    participant Cache as Redis<br/>Cache
    participant DB as PostgreSQL
    participant KafkaQ as Kafka<br/>Queue
    participant PushHandler as Push<br/>Handler
    participant FCM as FCM<br/>(Google)
    participant Events as Event<br/>Store

    Client->>API: POST /notifications/send<br/>(user_ids, template_id, vars)
    activate API

    API->>API: Validate JWT, check rate limit
    API->>Cache: Check user rate limit (RateLimiter)
    Cache-->>API: OK (count: 2/10 per hour)

    API->>DB: GET template (template_id)
    DB-->>API: { push_config, email_config, sms_config }

    API->>NotifSvc: sendNotifications(campaign)
    deactivate API
    activate NotifSvc

    NotifSvc->>Cache: Load user preferences (user_ids)
    Cache-->>NotifSvc: [{ user_id, push_enabled, email_enabled }]

    loop For each user
        NotifSvc->>NotifSvc: Resolve variables ({{name}})
        NotifSvc->>Cache: Check dedup_key (idempotency)

        alt Not duplicate
            NotifSvc->>DB: INSERT notification rows<br/>(status: "queued")
            activate DB
            DB-->>NotifSvc: [notification_ids]
            deactivate DB

            loop For each channel (push, email, sms)
                NotifSvc->>KafkaQ: PUSH message<br/>{ notification_id, channel, content }
            end
        else Duplicate
            NotifSvc-->>NotifSvc: Skip (return cached response)
        end
    end

    deactivate NotifSvc
    API-->>Client: { campaign_id, queued: 100 }

    par Async processing
        KafkaQ->>PushHandler: Consume message
        activate PushHandler

        PushHandler->>DB: SELECT user device_tokens
        DB-->>PushHandler: [token1, token2, ...]

        loop For each device token
            PushHandler->>FCM: POST /send<br/>{ registration_token, message }
            activate FCM
            FCM-->>PushHandler: { message_id, success: true }
            deactivate FCM

            PushHandler->>DB: UPDATE notification<br/>(status: "sent", provider: "fcm")
            PushHandler->>Events: EMIT notification.sent event
        end
        deactivate PushHandler

        KafkaQ->>Events: Webhook callback<br/>Async delivery status
    end
```

**Step-by-Step Workflow**:

1. **Client sends request**: Application calls `POST /notifications/send` with user IDs, template, variables
2. **API validates**: Check JWT auth, verify template exists, enforce rate limits
3. **Load preferences**: Query Redis cache for user notification settings (push/email/sms enabled, quiet hours)
4. **Deduplicate**: Check Redis for `dedup_key` (idempotency token) to prevent re-sends on retry
5. **Insert records**: Create notification rows in PostgreSQL with status "queued"
6. **Queue to Kafka**: Publish message per channel (push, email, SMS) to Kafka queue
7. **Async handlers consume**:
   - **Push Handler**: Gets device tokens, sends to FCM/APNS
   - **Email Handler**: Formats email, sends via SendGrid
   - **SMS Handler**: Sends via Twilio
8. **Update status**: As delivery succeeds/fails, update notification status
9. **Fire events**: Log delivery events (sent, delivered, read, clicked) to TimescaleDB
10. **Webhooks**: Receive delivery callbacks from providers, update status again

---

## 6. Deep Dive: Critical Components

### A. Multi-Channel Retry & Fallback Strategy

| Aspect | Challenge | Solution |
|--------|-----------|----------|
| **Provider Failure** | SendGrid down, FCM rate-limited | Multiple providers per channel (primary, secondary, tertiary) |
| **Retry Logic** | Exponential backoff, max attempts | Exponential backoff: 1s, 2s, 4s, 8s, 16s, 32s (max 6 retries over 1 min) |
| **Idempotency** | Duplicate sends on retry | Dedup key in Redis, check before consuming from Kafka |
| **Dead Letter** | Notification fails all retries | Dead Letter Queue in Kafka, manual review, fallback channel (e.g., email if push fails) |
| **Channel Fallback** | Push disabled, email enabled | If push fails after max retries, automatically send via email |

**Retry Strategy**:
```
Attempt 1: T+1s
├─ Provider: FCM
├─ Status: queued → sent

Attempt 2: T+3s (2s later)
├─ Delivery callback: delivered
├─ Final status: delivered

If all FCM retries fail:
├─ Provider: APNS (secondary)
├─ Retry logic restarts

If all push retries fail:
├─ Fallback channel: email
├─ Send via SendGrid instead
└─ Notify user via email instead
```

### B. Rate Limiting & Quota Management

| Aspect | Challenge | Solution |
|--------|-----------|----------|
| **Per-User Rate Limit** | Prevent notification spam | 10 notifications/hour per user, configurable by tenant |
| **Per-Provider Quota** | FCM/SendGrid limits | Monitor provider rate limits, queue backpressure, adaptive throttling |
| **Burst Handling** | Marketing campaign spike | Permit bursts up to 1.5x/sec (token bucket algorithm), queue excess |
| **Fair Queuing** | High-priority notifications delayed by low-priority | Separate Kafka topic partitions by priority (critical, high, normal, low) |

**Token Bucket Implementation** (Redis):
```
SCRIPT (Lua):
key = "rate_limit:{user_id}:{hour}"
tokens = 10
window = 3600 seconds
capacity = 10

current = GET key
if current < capacity:
  INCR key
  EXPIRE key window
  return "ok"
else:
  return "rate_limited"
```

### C. Delivery Tracking & Analytics

| Aspect | Challenge | Solution |
|--------|-----------|----------|
| **Event Ordering** | Events arrive out-of-order | Use timestamp + sequence number, client-side merge |
| **Duplication** | Webhook called multiple times | Dedup on (notification_id, event_type, timestamp) tuple |
| **Delivery Time SLA** | Track P50, P99, P99.9 latency | Log timestamp at each stage (queued, sent, delivered, read) |
| **Attribution** | Which notification caused purchase? | Track notification_id through conversion funnel |

**Event Schema**:
```sql
-- TimescaleDB hypertable
notification_events:
  notification_id
  user_id
  event_type (sent, delivered, read, clicked, bounced)
  timestamp (source of truth)
  sequence_no (for ordering)
  metadata: {
    provider: "fcm",
    device_type: "ios",
    provider_message_id: "...",
    http_status: 200,
    latency_ms: 450,
    error: null
  }
```

---

## 7. Scalability & Performance

### Per-Layer Scaling

#### Notification API
- **Throughput**: 500 RPS per instance
- **500 RPS peak** → 1+ instance (3+ for HA)
- **Auto-scale**: Add instance if P99 latency > 100ms

#### Notification Service (Core Logic)
- **Throughput**: 2000 RPS per instance
- **500 RPS peak** → 1 instance (3+ for HA)
- **Partition by**: user_id (hash), template_id for load balance

#### Kafka Queue
- **Brokers**: 3-5 brokers per cluster
- **Partitions**: 20+ per topic (scale with handler count)
- **Throughput**: 500k messages/sec per cluster
- **Replication factor**: 2 (durability + failover)

#### Push Handler
- **Throughput**: FCM supports 10k requests/sec per project
- **Instances**: 10-20 (batch requests together)
- **Batch size**: 500 notifications per FCM request (max)
- **Concurrency**: 100 parallel requests per instance

#### Email Handler
- **Throughput**: SendGrid allows 100k/day or 1200 RPS (with planning)
- **Instances**: 5-10 instances
- **Rate limit**: Soft limit 10 requests/sec per instance

#### SMS Handler
- **Throughput**: Twilio allows 1000 concurrent connections
- **Instances**: 2-5 instances
- **Rate limit**: 100 messages/sec per account
- **Cost**: $0.0075 per SMS (monitor spend)

#### Database (PostgreSQL)
- **Writes**: 500 inserts/sec (notifications table)
- **Capacity**: 16 vCPU, 64 GB RAM
- **Partitioning**: Notifications by date (monthly), events by day
- **Replication**: 2 read replicas for event queries

#### Cache (Redis)
- **Cluster size**: 30-50 nodes
- **Per-node memory**: 8 GB
- **Keyspace**: User preferences (cache pre-load for hot users)
- **Eviction policy**: LRU, auto-expire rate limit keys

### Query Optimization

```sql
-- Get user notification preferences (cached 99% of time)
SELECT push_enabled, email_enabled, sms_enabled, quiet_start, quiet_end
FROM notification_preferences
WHERE user_id = $1;
-- Cache in Redis: prefs:{user_id}

-- Get pending notifications for retry
SELECT notification_id, user_id, channel, provider
FROM notifications
WHERE status IN ('queued', 'sent') AND created_at > NOW() - INTERVAL '1 hour'
LIMIT 1000;
-- Index: idx_notifications_status

-- Get recent delivery events for analytics
SELECT event_type, COUNT(*) as count, AVG(latency_ms) as avg_latency
FROM notification_events
WHERE timestamp > NOW() - INTERVAL '1 hour'
GROUP BY event_type;
-- TimescaleDB time-series optimized
```

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios

| Failure | Impact | Detection | Recovery |
|---------|--------|-----------|----------|
| **API Server Down** | Cannot accept new requests | Health check fails | Auto-restart, LB failover to other instances |
| **Kafka Down** | Queued notifications lost | Broker offline | Replication factor 2, pick new leader (seconds) |
| **Database Down** | Cannot read prefs, log events | Connection pool exhausts | Failover to read replica (30s RTO) |
| **FCM Rate Limited** | Push notifications delayed | 429 response from FCM | Exponential backoff, queue backpressure |
| **SendGrid Down** | Email sending fails | 5xx from SendGrid | Fallback to AWS SES (secondary) |
| **Redis Down** | Slow preference lookups, rate limit misses | Connection timeout | Fallback to database (slower), multi-AZ replication |
| **Handler Service Crash** | Notifications stuck in Kafka | No consumer heartbeat | Rebalance to other handlers, replay from checkpoint |

### Durability & Availability

**At-Least-Once Delivery Guarantee**:
1. **Idempotency**: Dedup key prevents duplicates on retry
2. **Durable Queue**: Kafka replicated to 2 brokers
3. **Persistent Log**: Notification status stored in PostgreSQL
4. **Offset Commit**: Handlers commit offset only after successful delivery

**Availability SLA**:
- **Target**: 99.99% uptime (52 min/year downtime)
- **Multi-region**: Primary (US-East), secondary (US-West), DR (EU)
- **Database**: Multi-AZ with automatic failover
- **RTO**: < 5 minutes for most failures
- **RPO**: < 1 minute (Kafka retention)

---

## 9. Monitoring & Observability

### Key Metrics

| Metric | Type | Target | Tool |
|--------|------|--------|------|
| **End-to-End Latency** (P50, P99) | Latency | Push < 5s, Email < 10s | DataDog |
| **RPS by Channel** | Throughput | 500 RPS peak | Prometheus |
| **Delivery Rate** | % | > 99% success | Custom metrics |
| **Bounced/Failed %** | % | < 1% | DataDog |
| **Provider API Latency** | Latency | < 500ms | DataDog |
| **Kafka Consumer Lag** | Lag | < 10s | Kafka metrics |
| **Database Query Latency** | Latency | P99 < 50ms | RDS Performance |
| **Cache Hit Ratio** | % | > 90% | Redis metrics |
| **Error Rate by Provider** | % | < 0.1% | DataDog |
| **Cost per Notification** | $ | < $0.001 avg | Custom billing |

### Logging & Tracing

**Structured Logs** (JSON):
```json
{
  "timestamp": "2026-03-17T14:23:45Z",
  "level": "INFO",
  "service": "notification-service",
  "campaign_id": "camp_123",
  "user_id": "user_456",
  "notification_id": "notif_789",
  "channel": "push",
  "provider": "fcm",
  "status": "sent",
  "latency_ms": 450,
  "trace_id": "trace_abc"
}
```

**Distributed Tracing** (Jaeger):
- Trace from API → Service → Kafka → Handler → Provider
- Sample 5% in production, 100% for failed notifications

**Alerts**:
- End-to-end latency P99 > 10s for 5 min
- Delivery failure rate > 1% for 2 min
- Kafka consumer lag > 1 min for 5 min
- Provider error rate > 5% for 2 min
- Database replication lag > 500ms for 5 min

---

## 10. Trade-offs & Alternatives

| Decision | Choice | Alternative | Trade-off |
|----------|--------|-------------|-----------|
| **Queue** | Kafka | RabbitMQ, AWS SQS | Kafka for high-throughput + replay; RabbitMQ simpler; SQS cost-effective but less control |
| **Retry Strategy** | Exponential backoff | Linear backoff, fixed delay | Exponential reduces load on provider; linear simpler |
| **Storage** | PostgreSQL + TimescaleDB | MongoDB, DynamoDB | SQL for consistency; Mongo flexible; DynamoDB pricey at scale |
| **Cache** | Redis | Memcached, local cache | Redis persistent + data structures; Memcached simpler; local single-node |
| **Multi-Provider** | Active-Passive | Active-Active | Simpler failover; active-active requires dedup logic |
| **Deduplication** | Redis + DB | DB only, Bloom filter | Redis fast; DB only slower; Bloom has false positives |
| **Provider Selection** | Priority-based routing | Round-robin, random | Priority ensures predictable fallback; others spread load |

---

## 11. Summary

The Notification Service decouples request handling (REST API) from delivery (async handlers) via Kafka, enabling independent scaling of each channel (push, email, SMS). **Reliability** is achieved through idempotent deduplication (Redis), multi-provider failover (FCM → APNS, SendGrid → SES), and at-least-once delivery semantics (Kafka replication). **Performance** targets 500 RPS peak by batching requests to providers (FCM batch size 500) and using Redis for 90%+ preference cache hits. **Cost optimization** is managed through provider fallback (expensive → cheap) and rate limiting (10 notifs/hour/user). **Observability** via structured logging, distributed tracing, and per-provider metrics enables rapid debugging of delivery issues.

---

## 12. References

- [Kafka: The Definitive Guide](https://kafka.apache.org/documentation/)
- [FCM Documentation](https://firebase.google.com/docs/cloud-messaging)
- [Apple Push Notification Service](https://developer.apple.com/documentation/usernotifications)
- [SendGrid API Reference](https://docs.sendgrid.com/api-reference/)
- [Twilio SMS API](https://www.twilio.com/docs/sms)
- [Designing Data-Intensive Applications (DDIA)](https://dataintensive.net/) - Martin Kleppmann
- [Building Reliable Systems at Scale](https://engineering.linkedin.com/) - LinkedIn Engineering
- [Idempotent APIs](https://api.example.com/docs/idempotency) - Stripe Blog
- [Redis Rate Limiting](https://redis.io/modules/redistimeseries/) - Redis Modules
- [TimescaleDB for Time-Series Data](https://docs.timescale.com/)
