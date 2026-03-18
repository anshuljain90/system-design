# System Design: Analytics / Metrics Platform (Datadog Alternative)

## 1. Requirements Clarification

### Functional Requirements (FRs)
- Ingest metrics from millions of applications and servers (1M+ data points/sec)
- Store time-series data with configurable retention (7 days to 1 year)
- Query metrics with flexible time ranges and aggregations
- Real-time dashboards and alerts with sub-minute evaluation
- Log aggregation and full-text search (200GB logs/day)
- Distributed tracing for request flow visualization
- Custom metrics and dimensions (cardinality: 100M+)

### Non-Functional Requirements (NFRs)
- **Availability**: 99.95% uptime (monthly)
- **Latency**: Metric ingestion <100ms p99, query response <1s p99
- **Scale**: 1M metrics/sec, 100k dashboard views/min, 50M log events/sec
- **Data Retention**: Configurable per metric (7 days - 1 year)
- **Cost**: $5-50 per host/month (competitive with Datadog)
- **Consistency**: Eventual consistency acceptable; no data loss

### Out of Scope
- APM (Application Performance Monitoring) sampling optimization
- Real-time machine learning anomaly detection
- Kubernetes-native observability (prometheus scraping)
- Complex multi-tenant isolation policies

---

## 2. Back-of-the-Envelope Estimation

### Traffic Estimates
- **Metrics Ingestion**: 1M metrics/sec (1 billion/day)
- **Concurrent Users**: 50,000 dashboard views/min = 833 RPS
- **Cardinality**: 100M unique metric combinations (host × metric × tags)
- **Log Events**: 50M events/sec = 100 billion/day
- **Trace Spans**: 100k spans/sec = 8.6B spans/day (1% sample rate)

### Storage Estimation
- **Time-Series Data**: 1M metrics/sec × 60s × 8 bytes × 365 days ÷ 10 (compression) = 2.6 PB/year
- **With Retention Tiers**:
  - High-res (1-day): 86GB/day
  - 1-min resolution (30-day): 5.4 TB
  - 1-hour resolution (1-year): 150 TB
- **Log Storage**: 50M events/sec × 500 bytes × 365 days ÷ 10 (compression) = 730 TB/year
- **Trace Storage**: 8.6B spans/day × 1KB × 30 days ÷ 10 (compression) = 26 TB

### Bandwidth Estimation
- **Inbound (Metrics)**: 1M metrics/sec × 100 bytes = 100 Mbps
- **Inbound (Logs)**: 50M events/sec × 500 bytes = 20 Gbps
- **Inbound (Traces)**: 100k spans/sec × 1KB = 100 Mbps
- **Total Inbound**: 20 Gbps (logs dominate)
- **Outbound (Queries)**: 50k RPS × 50KB = 2.5 Gbps

### Cache Requirements
- **Hot Metric Cache**: 10M frequently queried metrics × 1KB = 10 GB
- **Dashboard Cache**: 5,000 dashboards × 50KB = 250 MB
- **Query Results Cache**: 100k cached queries × 100KB = 10 GB

---

## 3. API Design

### Metrics Ingestion API

```
# Push Metrics
POST /api/v1/series
Content-Type: application/json

Request:
{
  "series": [
    {
      "metric": "system.cpu.usage",
      "timestamp": 1710704400,
      "value": 65.5,
      "tags": [
        "env:prod",
        "host:server-1",
        "region:us-east-1"
      ],
      "type": "gauge"
    },
    {
      "metric": "app.requests.count",
      "timestamp": 1710704400,
      "value": 1500,
      "tags": ["service:api", "endpoint:/users"],
      "type": "count"
    }
  ]
}

Response:
{
  "status": "ok",
  "errors": 0,
  "series_accepted": 2
}

# Query Metrics
GET /api/v1/query
Query Parameters:
  - query: "avg:system.cpu.usage{env:prod}" (required)
  - from: 1710618000 (Unix timestamp)
  - to: 1710704400
  - interval: 60 (seconds, optional)

Response:
{
  "status": "ok",
  "series": [
    {
      "metric": "avg:system.cpu.usage",
      "tags": [
        "env:prod",
        "host:server-1",
        "region:us-east-1"
      ],
      "points": [
        [1710618000, 45.2],
        [1710618060, 46.1],
        [1710618120, 47.3]
      ],
      "aggregator": "avg",
      "interval": 60
    }
  ]
}
```

### Logs Ingestion & Query API

```
# Push Logs
POST /api/v1/logs
Content-Type: application/json

Request:
{
  "logs": [
    {
      "message": "User login failed",
      "timestamp": 1710704400000,
      "hostname": "web-server-1",
      "service": "auth-service",
      "level": "error",
      "tags": ["env:prod", "region:us-east-1"],
      "attributes": {
        "user_id": "12345",
        "attempts": 3
      }
    }
  ]
}

Response: { "status": "accepted" }

# Query Logs
GET /api/v1/logs/search
Query Parameters:
  - query: "service:auth AND level:error" (Lucene syntax)
  - from: 1710618000
  - to: 1710704400
  - limit: 100

Response:
{
  "logs": [
    {
      "id": "log_abc123",
      "message": "User login failed",
      "timestamp": 1710704400000,
      "hostname": "web-server-1",
      "level": "error",
      "tags": ["env:prod"]
    }
  ],
  "total": 5000,
  "has_more": true,
  "cursor": "cursor_next_page_123"
}
```

### Traces API

```
# Push Traces
POST /api/v1/traces
Content-Type: application/json

Request:
{
  "traces": [
    {
      "trace_id": "trace_abc123def456",
      "spans": [
        {
          "span_id": "span_1",
          "parent_span_id": null,
          "operation_name": "http.request",
          "service": "api-gateway",
          "start_time": 1710704400000000,
          "duration": 125000,
          "tags": {
            "http.method": "GET",
            "http.url": "/api/users",
            "http.status_code": 200
          }
        },
        {
          "span_id": "span_2",
          "parent_span_id": "span_1",
          "operation_name": "db.query",
          "service": "user-service",
          "start_time": 1710704400050000,
          "duration": 75000,
          "tags": {
            "db.type": "postgresql",
            "db.statement": "SELECT * FROM users"
          }
        }
      ]
    }
  ]
}

Response: { "status": "ok", "traces_accepted": 1 }
```

---

## 4. Data Model / Schema Design

### Technology Choices
- **Time-Series Data**: InfluxDB / TimescaleDB (for storage)
- **Logs**: Elasticsearch / OpenSearch (full-text indexing, fast queries)
- **Traces**: Cassandra / DynamoDB (distributed, high write throughput)
- **Aggregations**: Apache Druid (fast OLAP queries on metrics)
- **Metadata**: PostgreSQL (cardinality tracking, series discovery)

### Schema Design

#### Time-Series Table (InfluxDB Representation)
```
# Logical Schema
{
  "database": "metrics",
  "measurement": "cpu_usage",
  "time": "2026-03-17T14:30:00Z",
  "fields": {
    "value": 65.5
  },
  "tags": {
    "env": "prod",
    "host": "server-1",
    "region": "us-east-1"
  }
}

# Physical Storage (TSDB)
Key: {metric_id}|{timestamp}|{tag_set_hash}
Value: {field_values} (compressed)
Encoding: Delta compression (1 byte per point)
```

#### Logs Table (Elasticsearch Mapping)
```json
{
  "mappings": {
    "properties": {
      "@timestamp": { "type": "date" },
      "message": { "type": "text" },
      "hostname": { "type": "keyword" },
      "service": { "type": "keyword" },
      "level": { "type": "keyword" },
      "tags": { "type": "keyword" },
      "attributes": { "type": "nested" },
      "raw": { "type": "keyword", "index": false }
    }
  }
}
```

#### Traces Table (Cassandra Schema)
```sql
CREATE TABLE traces (
  trace_id UUID PRIMARY KEY,
  spans LIST<FROZEN<struct>> STATIC,
  service TEXT,
  start_time BIGINT,
  duration INT,
  tags MAP<TEXT, TEXT>
) WITH CLUSTERING ORDER BY (start_time DESC);

-- Index for service name queries
CREATE INDEX ON traces(service);
```

#### Metadata Table (PostgreSQL)
```sql
CREATE TABLE metrics_metadata (
  metric_id BIGINT PRIMARY KEY,
  metric_name VARCHAR(255),
  metric_type VARCHAR(50), -- gauge, counter, histogram
  cardinality INT,
  first_seen TIMESTAMP,
  last_seen TIMESTAMP,
  retention_days INT,
  created_at TIMESTAMP
);

CREATE TABLE tag_index (
  tag_key VARCHAR(100),
  tag_value VARCHAR(1000),
  metric_ids BIGINT[],
  cardinality INT,
  PRIMARY KEY (tag_key, tag_value)
);
```

---

## 5. High-Level Design

### Architecture Diagram

```
┌────────────────────────────────────────────────────────────────────┐
│                    DATA SOURCES (1M+ agents)                       │
│  Servers, Apps, Containers, Kubernetes, Cloud Services            │
└────────────────────────┬───────────────────────────────────────────┘
                         │
        ┌────────────────┼────────────────┐
        │                │                │
        ▼                ▼                ▼
    ┌────────┐      ┌────────┐      ┌──────────┐
    │ Metrics│      │ Logs   │      │ Traces   │
    │ (1M/s) │      │(50M/s) │      │(100k/s)  │
    └────────┘      └────────┘      └──────────┘
        │                │                │
        ▼                ▼                ▼
    ┌─────────────────────────────────────────────┐
    │          Kafka / Kinesis (Message Queue)    │
    │  - Buffering & deduplication (1hr buffer)  │
    │  - 5 partitions per topic type              │
    └─────────────────────────────────────────────┘
        │                │                │
        ▼                ▼                ▼
    ┌──────────┐   ┌──────────┐   ┌──────────┐
    │ Stream   │   │ Stream   │   │ Stream   │
    │Processor │   │Processor │   │Processor │
    │(Flink)   │   │(Flink)   │   │(Flink)   │
    └──────────┘   └──────────┘   └──────────┘
        │                │                │
        ├─ Aggregations  │                │
        ├─ Downsampling  ├─ Parsing       │
        └─ Pre-alerts    └─ Indexing      └─ Span assembly
        │                │                │
        ▼                ▼                ▼
    ┌─────────────────────────────────────────────┐
    │       Storage Layer (Multi-Tier)             │
    │                                              │
    │  ┌────────────┐  ┌────────────┐  ┌────────┐│
    │  │ InfluxDB   │  │Elasticsearch│ │Cassandra││
    │  │ (1-day)    │  │(30-day)    │  │(30-day) ││
    │  │ High-res   │  │Logs        │  │Traces   ││
    │  └────────────┘  └────────────┘  └────────┘│
    │                                              │
    │  ┌────────────────┐  ┌────────────────┐    │
    │  │ TimescaleDB    │  │ Apache Druid    │    │
    │  │ (1-year,hourly)│  │ (1-year, OLAP)  │    │
    │  └────────────────┘  └────────────────┘    │
    └─────────────────────────────────────────────┘
        │
        ├─ Cache Layer (Redis)
        │  ├─ Hot metrics (recent 10M)
        │  ├─ Popular queries
        │  └─ Dashboard data
        │
        ├─ Metadata Layer (PostgreSQL)
        │  ├─ Metric definitions
        │  ├─ Tag index
        │  └─ Cardinality tracking
        │
        └─ Query Layer (API Servers)
           ├─ /api/v1/query (metrics)
           ├─ /api/v1/logs (search)
           ├─ /api/v1/traces (tracing)
           └─ /api/v1/alerts (rules)

┌──────────────────────────────────────────────────┐
│      Frontend / Dashboarding Layer               │
│  - React / Vue dashboard editor                  │
│  - Real-time updates (WebSocket)                 │
│  - Alerting UI                                   │
└──────────────────────────────────────────────────┘
```

### Component Table

| Component | Purpose | Tech | Scale |
|-----------|---------|------|-------|
| **Agent** | Collect metrics from hosts/apps | Telegraf, Datadog Agent | 1M agents |
| **Message Queue** | Buffer and dedup data | Kafka (5 partitions × 3 replicas) | 20 Gbps inbound |
| **Stream Processor** | Real-time aggregations | Apache Flink (100 task managers) | 1M events/sec |
| **Metrics Storage** | Time-series database | InfluxDB (hot) + TimescaleDB (historical) | 1B metrics/day |
| **Logs Storage** | Full-text indexed logs | Elasticsearch (20 nodes, 100 shards) | 50M logs/sec |
| **Traces Storage** | Distributed traces | Cassandra (9 nodes, RF=3) | 8.6B spans/day |
| **Metadata DB** | Series definitions, tags | PostgreSQL with replicas | 100M metrics metadata |
| **Cache Layer** | Hot data caching | Redis Cluster (8 shards) | 1.6M ops/sec |
| **Query API** | REST API for queries | Node.js/Go (50 servers) | 5k QPS |
| **Alerting Engine** | Alert evaluation | Custom service + Kafka | 1M rules evaluation/min |
| **Dashboard** | Visualization frontend | React + WebSocket | 50k concurrent views |

### Core Workflow

#### Mermaid Sequence Diagram

```mermaid
sequenceDiagram
    actor Agent as Agent (Server)
    participant Gateway as Ingestion Gateway
    participant Kafka as Kafka Topic
    participant Processor as Stream Processor
    participant TSDB as InfluxDB
    participant Redis as Redis Cache
    participant User as Dashboard User
    participant API as Query API
    participant Elasticsearch as Elasticsearch

    Agent->>Gateway: POST /api/v1/series (metrics)
    Gateway->>Gateway: Validate schema
    Gateway->>Kafka: Publish to metrics-raw topic
    Gateway-->>Agent: 202 Accepted

    Processor->>Kafka: Consume batch (1000 metrics)
    Processor->>Processor: Aggregate (sum, avg, max)
    Processor->>Processor: Downsample to 1-min resolution
    Processor->>TSDB: Write high-res data (1s interval)
    Processor->>Redis: Update metric:{name} cache (TTL: 5min)

    alt Alert Evaluation
        Processor->>Processor: Check alert rules (1M rules)
        Processor-->>Processor: Threshold exceeded? Send notification
    end

    User->>API: GET /api/v1/query (query recent metrics)
    API->>Redis: GET metric:{name}:{tag_set}
    alt Cache Hit
        Redis-->>API: Return cached points (5min old)
    else Cache Miss
        API->>TSDB: Query points from 1h ago
        TSDB-->>API: Return time-series data
        API->>Redis: Cache result (TTL: 5min)
    end
    API-->>User: Return JSON response (p99 <1s)

    Agent->>Gateway: POST /api/v1/logs (log lines)
    Gateway->>Kafka: Publish to logs-raw topic
    Processor->>Elasticsearch: Bulk index logs (every 5s)
    Elasticsearch-->>Processor: Bulk index response

    User->>API: GET /api/v1/logs/search?query="error"
    API->>Elasticsearch: Search logs (last 24h, match query)
    Elasticsearch-->>API: Return 100 results + cursor
    API-->>User: Return paginated logs
```

#### Step-by-Step Workflow

1. **Metrics Ingestion**
   - Agent collects metrics every 10s
   - Pushes to ingestion gateway (HTTP/gRPC)
   - Gateway validates schema and publishes to Kafka

2. **Stream Processing**
   - Flink consumes from Kafka topic
   - Performs real-time aggregations (sum, avg, max, p99)
   - Downsamples to 1-min and 1-hour resolutions
   - Checks alert thresholds (1M rules in-memory)

3. **Storage Tiers**
   - High-resolution (1-sec): InfluxDB (24 hours, then purged)
   - Standard (1-min): TimescaleDB (30 days)
   - Low-resolution (1-hour): Apache Druid (1 year)

4. **Query Path**
   - User creates dashboard or ad-hoc query
   - Query API receives request
   - Checks Redis cache (55% hit rate)
   - Queries TSDB if cache miss
   - Returns results in <1s p99

5. **Logs Processing**
   - Logs arrive at gateway with metadata
   - Parsed for structure (JSON/text)
   - Indexed into Elasticsearch (5s batch)
   - Full-text search available within 10s

6. **Alerts**
   - Alert rules defined in PostgreSQL
   - Flink evaluates every 60s
   - Triggers notifications (email, PagerDuty, Slack)
   - Stores alert history for debugging

---

## 6. Deep Dive: Critical Components

### Component 1: Kafka Message Queue (Buffering & Deduplication)

| Aspect | Trade-off | Decision |
|--------|-----------|----------|
| **Topic Architecture** | Single vs Multiple | 3 topics: metrics, logs, traces (independent scaling) |
| **Partitions** | 5 vs 20 | 20 partitions (1M metrics/s ÷ 50k/partition = 20 partitions) |
| **Replication** | RF=2 vs RF=3 | RF=3 (99.99% availability, cross-AZ) |
| **Retention** | 1hr vs 24hr | 1hr (buffer during processing outages, cost) |
| **Compression** | Gzip vs Snappy | Snappy (faster decompression, network cost) |
| **Deduplication** | Producer vs Consumer | Producer-side deduplication (idempotent, 5min window) |

**Configuration:**
```properties
num.partitions=20
replication.factor=3
min.insync.replicas=2
compression.type=snappy
retention.ms=3600000
enable.idempotence=true
dedup.window.ms=300000
```

### Component 2: Apache Flink Stream Processor

| Aspect | Trade-off | Decision |
|--------|-----------|----------|
| **Parallelism** | 100 vs 200 tasks | 100 task managers (20 slots each = 2,000 total) |
| **State Backend** | RocksDB vs In-Memory | RocksDB (fault tolerance, large state: 50GB) |
| **Windowing** | Tumbling vs Sliding | Tumbling 1-min window (non-overlapping, simpler) |
| **Aggregation** | Stateful vs Sessionization | Stateful (sum, avg, p99 per metric per window) |
| **Checkpointing** | Every 10s vs 60s | Every 30s (balance latency vs overhead) |
| **Late Data** | Allowed vs Dropped | Allow 5min late (reprocess with updated value) |

**Example Job:**
```java
// Pseudo-code for Flink aggregation job
DataStream<Metric> metrics = env
  .addSource(new KafkaSource(...))
  .map(m -> new Metric(m.name, m.value, m.timestamp, m.tags))
  .keyBy(m -> m.name + ":" + m.tags)
  .window(TumblingEventTimeWindows.of(Time.minutes(1)))
  .aggregate(new AggregateMetrics())  // sum, avg, p99
  .addSink(new InfluxDBSink());

// Outputs: (metric_name, {sum, avg, max, p99}, timestamp)
```

### Component 3: Elasticsearch for Log Search

| Aspect | Trade-off | Decision |
|--------|-----------|----------|
| **Shards** | 50 vs 100 | 100 shards (50M logs/sec ÷ 500k/shard) |
| **Replicas** | 1 vs 2 | 2 replicas (99.99% availability) |
| **Refresh Rate** | 1s vs 30s | 10s (balance latency vs indexing overhead) |
| **Field Type** | Keyword vs Text | Keyword for tags (exact match), Text for message (FTS) |
| **Index Rotation** | Daily vs Hourly | Hourly (easier purge of old data, better deletion perf) |
| **Compression** | Default vs Best | Best compression (50% reduction in storage) |

**Query Performance:**
- Single term: <50ms
- Complex Boolean: <200ms
- Aggregations: <500ms

---

## 7. Scalability & Performance

### Scaling Per Layer

#### Ingestion Gateway
- **Stateless API servers**: 50 instances (2,000 total RPS = 20 Gbps)
- **Load balancer**: ALB with target tracking (CPU >70%)
- **Max throughput**: 100 Gbps (scale horizontally, no bottleneck)

#### Message Queue (Kafka)
- **Brokers**: 12 brokers (3 per AZ, RF=3)
- **Throughput**: 20 Gbps sustainable
- **Burst**: 40 Gbps for 5 minutes (overprovisioned 2x)
- **Consumer lag monitoring**: Alert if lag >1hr

#### Stream Processor (Flink)
- **Task Managers**: 100 instances (2,000 slots)
- **Metrics processed**: 1M/sec per 10 slots = 200k/slot
- **Memory**: 4GB per slot, 8TB total
- **Checkpoint state**: 50GB RocksDB

#### Time-Series Storage
- **InfluxDB**: 9 nodes cluster (3 per AZ)
  - Write throughput: 1M metrics/sec
  - Retention: 24 hours (then moved to TimescaleDB)

- **TimescaleDB**: PostgreSQL with time-series extension
  - Nodes: 6 (read replicas)
  - Storage: 5TB hot data (30-day retention)
  - Queries: Index-optimized range scans

#### Search Storage (Elasticsearch)
- **Nodes**: 20 (data nodes)
- **Shards**: 100 (50M logs/sec ÷ 500k/shard = 100)
- **Refresh**: 10s (balance latency vs CPU)
- **Heap Memory**: 31GB per node (60% rule)

### Optimization Strategies

**Query Optimization:**
```
1. Pre-aggregate metrics (aggregate at stream time)
2. Materialized views for popular queries
   - SELECT avg(cpu) WHERE env='prod' GROUP BY host
3. Column-oriented storage (Druid for OLAP queries)
4. Query result caching (Redis, 5-30min TTL)
```

**Cardinality Management:**
```
Alert if cardinality grows >10% month-over-month
Enforce tag limits per metric:
  - Max 100 tag combinations per metric
  - Max 10 tags per data point
Purge unused metric/tag combinations after 7 days
```

**Storage Optimization:**
```
Delta compression: Consecutive points differ by ~1 byte
Timestamp compression: Store deltas, not absolute time
Field compression: Only store non-null fields
Metadata compression: Reuse strings (intern pool)

Example: 1M metrics/sec × 8 bytes = 8MB/s
With compression: 8MB/s ÷ 10 = 0.8MB/s (on disk)
```

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios & Mitigation

| Failure | Impact | Detection | Recovery |
|---------|--------|-----------|----------|
| **Kafka Broker Down** | 1/12 partitions lose replica | Replica count <RF=3 | Elect new leader (<1sec) |
| **Flink Task Fails** | Duplicates in aggregation (at-least-once) | Task fails, heartbeat timeout | Restore from checkpoint (1-2sec) |
| **InfluxDB Node Down** | 33% capacity loss (RF=3) | Node health check | Rebalance to 2 replicas, new node |
| **Elasticsearch Shard Fails** | Search latency increases | Shard unassigned alert | Shard recovery (5-10 min) |
| **Network Partition** | Split-brain scenario | Quorum voting (Raft) | Minority partition becomes read-only |
| **Metrics Backlog** | Consumer lag grows | Lag monitoring >1hr | Add more Flink slots or pause processing |
| **Query Timeout** | Dashboard displays error | Query <1s timeout | Return partial results / cached data |

### Data Durability

| Component | Durability | RPO | RTO |
|-----------|-----------|-----|-----|
| **Kafka** | 99.9999% (RF=3) | 0 | <1 sec |
| **InfluxDB** | 99.999% (RF=3, WAL) | 0 | <10 sec |
| **TimescaleDB** | 99.99999% (sync replicas) | 0 | <1 min |
| **Elasticsearch** | 99.99% (shard recovery) | <5 sec | <10 min |
| **PostgreSQL (Metadata)** | 99.99999% (sync replicas) | 0 | <1 min |

### Recovery Procedures

**Metrics Recovery (if InfluxDB outage >24h):**
- Replay Kafka topic from last offset
- Re-ingest into new InfluxDB cluster
- Backfill TimescaleDB with aggregates

**Logs Recovery (if Elasticsearch outage >30 days):**
- Replay from S3 backup (daily snapshots)
- Re-index into new cluster
- Switch DNS after validation

---

## 9. Monitoring & Observability

### Key Metrics Table

| Category | Metric | Threshold | Alert |
|----------|--------|-----------|-------|
| **Ingestion** | Requests/sec | 1M (metrics) | >1.2M for 2min |
| | Avg latency | <100ms p99 | >500ms for 2min |
| | Error rate | <0.01% | >0.1% for 1min |
| **Processing** | Consumer lag | <1hr | >2hr for 5min |
| | Processing latency | <5sec | >30sec for 2min |
| | Flink checkpoint time | <30sec | >60sec |
| **Storage** | Disk usage (InfluxDB) | <80% | >85% for 1hr |
| | Query latency | <1s p99 | >2s for 2min |
| | Replication lag | <1sec | >5sec for 2min |
| **Availability** | Uptime | 99.95% | Any 1min outage |
| | Shard replicas | =3 | Any shard <3 replicas |
| | Consumer lag | <1hr | >2hr for 5min |

### Logging & Tracing

**Structured Logs (JSON):**
```json
{
  "timestamp": "2026-03-17T14:32:45.123Z",
  "service": "flink-aggregator",
  "level": "INFO",
  "message": "Processed batch of metrics",
  "metrics_count": 50000,
  "processing_time_ms": 245,
  "window_timestamp": 1710704400000,
  "trace_id": "trace_abc123"
}
```

**Metrics (Prometheus format):**
```
# HELP pipeline_throughput_metrics_per_second Metrics processed per second
# TYPE pipeline_throughput_metrics_per_second gauge
pipeline_throughput_metrics_per_second{job="flink-aggregator"} 850000

# HELP pipeline_lag_seconds Consumer lag in seconds
# TYPE pipeline_lag_seconds gauge
pipeline_lag_seconds{job="flink-aggregator"} 45
```

---

## 10. Trade-offs & Alternatives

| Decision | Chosen | Alternative | Rationale |
|----------|--------|-------------|-----------|
| **Stream Processor** | Apache Flink | Spark Streaming | Flink: true stream, sub-second latency; Spark: micro-batch, 500ms+ |
| **Metrics Storage** | InfluxDB + TimescaleDB | Prometheus + Cortex | InfluxDB: better writes (1M/s); Cortex: better multi-tenancy |
| **Logs Storage** | Elasticsearch | Splunk | ES: open-source, cheaper at scale; Splunk: more features |
| **Trace Storage** | Cassandra | Jaeger backend | Cassandra: higher throughput; Jaeger: simpler deployment |
| **Message Queue** | Kafka | RabbitMQ | Kafka: higher throughput, partitioning; RMQ: simpler setup |
| **Caching** | Redis | Memcached | Redis: more data types; Memcached: simpler, faster gets |
| **Alert Engine** | Custom + Flink | Prometheus AlertManager | Custom: tied to streaming pipeline; Prometheus: simpler, less control |
| **Metadata DB** | PostgreSQL | MongoDB | PG: strong consistency, ACID; Mongo: flexible schema (not needed) |

---

## 11. Summary

This analytics platform ingests 1M metrics/sec, 50M logs/sec, and 100k spans/sec using a Kafka-based streaming architecture with Apache Flink for real-time aggregations, InfluxDB for hot metrics, Elasticsearch for logs, and Cassandra for traces. The system achieves 99.95% availability with multi-AZ replication, automatic failover, and comprehensive monitoring. Scalability is driven by horizontal scaling at each layer (stateless APIs, Kafka partitions, Flink tasks, distributed storage) with query latency <1s p99 and ingestion latency <100ms p99. Data retention spans from 24 hours (high-res) to 1 year (downsampled), with cost-optimized tiering.

---

## 12. References

- "Building Data Infrastructure at Airbnb": https://airbnb.io/how-airbnbs-real-time-analytics-microservice-powers-down-the-house/
- Apache Kafka: https://kafka.apache.org/
- Apache Flink Architecture: https://nightlies.apache.org/flink/flink-docs-master/
- InfluxDB Data Model: https://docs.influxdata.com/influxdb/
- Elasticsearch Architecture: https://www.elastic.co/guide/en/elasticsearch/reference/current/
- "Prometheus: A Next-Generation Monitoring System": https://prometheus.io/
- Designing Data-Intensive Applications (Kleppmann): https://dataintensive.dev/
- "How Uber Scales Its Real-Time Analytics": https://eng.uber.com/building-ubers-internal-search-platform/
