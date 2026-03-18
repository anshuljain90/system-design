# System Design: Distributed Message Queue (Apache Kafka)

## 1. Requirements Clarification

### Functional Requirements (FRs)
1. **Pub/Sub Pattern**: Producers publish messages to topics, consumers subscribe and receive
2. **Partitioning**: Distribute messages across multiple partitions for parallelism
3. **Ordering**: Messages within a partition maintain order (FIFO)
4. **Durability**: Messages persisted to disk, survive broker failures
5. **Consumer Groups**: Multiple consumers can process same topic (different groups)
6. **Offset Management**: Track consumer progress, replay from any offset
7. **Batch Processing**: Support high-throughput batch message consumption
8. **Message Retention**: Configurable message retention (time and size-based)
9. **Multi-topic Support**: Arbitrary number of topics with independent settings
10. **Replication**: Replicate messages across brokers for fault tolerance
11. **Compression**: Compress messages (snappy, gzip) to reduce storage/network
12. **Exactly-Once Semantics**: Optional transactional guarantees for critical messages

### Non-Functional Requirements (NFRs)
- **Throughput**: 1M+ messages/second cluster-wide
- **Latency**: <100ms end-to-end (publish to consume)
- **Availability**: 99.99% uptime with multi-broker replication
- **Scalability**: Horizontal scaling by adding brokers/partitions
- **Consistency**: Strong consistency within partition, eventual across cluster
- **Storage**: Multi-TB capacity per broker, manage retention periods
- **Reliability**: Zero message loss (with replication=3)
- **API**: Simple producer/consumer APIs with language support

### Out of Scope
- JMS specification (focus on Kafka protocol)
- Message queuing with TTL (use separate service)
- Real-time SQL queries (Kafka Streams/KSQL separate project)
- Multi-region federation (focus on single cluster)
- Security details (SSL/SASL discussed briefly)

---

## 2. Back-of-the-Envelope Estimation

### Scale & Traffic
- **Messages per second**: 1M TPS (target)
- **Message size**: 1 KB average
- **Topics**: 100-1,000 topics
- **Partitions**: 10 partitions per topic (10k+ partitions total)
- **Brokers**: 10 brokers (initial), scale to 100
- **Replication factor**: 3 (production standard)
- **Retention period**: 7 days (default)

### Storage Estimation

```
Daily throughput:
├─ 1M messages/sec * 86,400 sec = 86.4B messages/day
├─ 86.4B * 1 KB = 86.4 TB/day
├─ With replication factor 3: 259.2 TB/day

7-day retention:
├─ 259.2 TB/day * 7 days = 1.8 PB

Per broker (10 brokers):
├─ 1.8 PB / 10 = 180 TB per broker
└─ Actual disks needed: 20-25 TB (after compression)
```

### Throughput Analysis

```
Per broker capacity (with 8 cores, 64GB RAM):
├─ Network (10Gbps NIC): Max 1.25 GB/sec = 1.25M messages/sec (1KB msgs)
├─ Disk I/O (RAID10, 10 SSD): 200k IOP = 100MB/sec writes
├─ CPU: 500k messages/sec (with optimization)
└─ Bottleneck: Network → 1.25M msgs/sec per broker

For 1M cluster-wide: Need at least 1 broker, but for HA use 3+
For 10M msgs/sec: Need 10 brokers minimum
```

### Network Bandwidth

```
Upload (Producer → Broker):
├─ 1M msgs/sec * 1 KB = 1 GB/sec
├─ With replication: 1 GB/sec input, replication internally

Download (Consumer → Broker):
├─ 1M msgs/sec * 1 KB * N consumers = N GB/sec
├─ For 10 consumer groups: 10 GB/sec
└─ Total: 20 GB/sec sustained

Network requirements:
├─ 100Gbps total cluster capacity
└─ Oversubscription ratio: 2:1 (50Gbps inbound, 100Gbps total)
```

### Cache/Memory

```
In-memory buffer:
├─ Broker buffer: 1 GB per broker (for writes/reads)
├─ Producer buffer: 16 MB per producer (batching)
├─ Consumer buffer: 1 MB per consumer (prefetch)
└─ Total: Negligible compared to disk storage
```

---

## 3. API Design

### Producer API

#### Send Message (Async)
```
ProducerRecord<Key, Value>:
{
  topic: "user.events",
  partition: 5,           // optional; determined by key hash
  timestamp: 1710700000,
  key: "user_123",        // determines partition
  value: {
    event_type: "purchase",
    amount: 10000,
    currency: "USD"
  },
  headers: {
    "source": "mobile_app",
    "trace_id": "xyz123"
  }
}

API Call:
producer.send(record, (err, result) => {
  if (err) {
    console.log('Error:', err);
  } else {
    console.log('Sent:', result.partition, result.offset);
  }
});

Response (Callback):
{
  topic: "user.events",
  partition: 5,
  offset: 1000000,        // Message position in partition
  timestamp: 1710700000
}
```

#### Send Message (Sync)
```
try {
  RecordMetadata metadata = producer.send(record).get();
  System.out.println("Partition: " + metadata.partition());
  System.out.println("Offset: " + metadata.offset());
} catch (Exception e) {
  handleError(e);
}
```

#### Producer Configuration
```java
Properties props = new Properties();
props.put("bootstrap.servers", "broker1:9092,broker2:9092");
props.put("key.serializer", "org.apache.kafka.common.serialization.StringSerializer");
props.put("value.serializer", "org.apache.kafka.common.serialization.StringSerializer");
props.put("acks", "all");              // Wait for all replicas
props.put("retries", 3);               // Retry on failure
props.put("compression.type", "snappy");
props.put("linger.ms", 10);            // Batch messages for 10ms
props.put("batch.size", 16384);        // 16KB batch size

KafkaProducer<String, String> producer = new KafkaProducer<>(props);
```

### Consumer API

#### Subscribe to Topic
```
ConsumerRecords<K, V>:
{
  records: [
    {
      topic: "user.events",
      partition: 5,
      offset: 1000000,
      timestamp: 1710700000,
      key: "user_123",
      value: {
        event_type: "purchase",
        amount: 10000
      }
    },
    {
      topic: "user.events",
      partition: 5,
      offset: 1000001,
      timestamp: 1710700001,
      key: "user_456",
      value: {
        event_type: "view",
        product_id: "prod_789"
      }
    }
  ]
}

Consumer loop:
while (true) {
  ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(100));
  for (ConsumerRecord<String, String> record : records) {
    System.out.println(record.value());
    consumer.commitSync();  // Mark offset as consumed
  }
}
```

#### Consumer Configuration
```java
Properties props = new Properties();
props.put("bootstrap.servers", "broker1:9092,broker2:9092");
props.put("group.id", "notification-service");  // Consumer group
props.put("key.deserializer", "org.apache.kafka.common.serialization.StringDeserializer");
props.put("value.deserializer", "org.apache.kafka.common.serialization.StringDeserializer");
props.put("auto.offset.reset", "earliest");  // Start from beginning if no offset
props.put("enable.auto.commit", false);     // Manual commit for exactly-once
props.put("max.poll.records", 500);         // Fetch 500 messages per poll

KafkaConsumer<String, String> consumer = new KafkaConsumer<>(props);
consumer.subscribe(Arrays.asList("user.events", "order.events"));
```

#### Consumer Group Rebalancing
```
Scenario: Add new consumer to group

Before:
├─ Consumer 1: Partitions [0,1,2,3]
├─ Consumer 2: Partitions [4,5,6,7]
└─ Consumer 3: Partitions [8,9]

Rebalancing triggered:
├─ Stop all consumers
├─ Broker reassigns partitions
└─ Start all consumers

After (Round-robin):
├─ Consumer 1: Partitions [0,3,6,9]
├─ Consumer 2: Partitions [1,4,7]
├─ Consumer 3: Partitions [2,5,8]
└─ Duration: 5-10 seconds (stop-the-world)
```

---

## 4. Data Model / Schema Design

### Topic Structure

```
Topic: user.events

Partitions: 10 (distributed across brokers)
├─ Partition 0
│  ├─ Offset 0: {key: user_100, value: {...}, timestamp: 1710700000}
│  ├─ Offset 1: {key: user_101, value: {...}, timestamp: 1710700001}
│  └─ ... (1M+ messages per partition)
├─ Partition 1
│  ├─ Offset 0: {key: user_200, value: {...}}
│  └─ ...
└─ ... Partition 9

Retention:
├─ Time-based: 7 days
├─ Size-based: 100 GB per partition
└─ Deletion policy: Delete oldest segments

Replication:
├─ Replication factor: 3
├─ Leader: Broker 1 (primary write/read)
├─ Follower 1: Broker 2 (replica)
└─ Follower 2: Broker 3 (replica)
```

### Storage Layout (Single Broker)

```
Broker filesystem:
/var/kafka-logs/
├─ user.events-0/
│  ├─ 00000000000000000000.log (segment 0, offsets 0-999,999)
│  ├─ 00000000000000000000.index (offset index)
│  ├─ 00000000000000000000.timeindex (timestamp index)
│  ├─ 00000000001000000000.log (segment 1, offsets 1M-1.999M)
│  └─ ...
├─ user.events-1/
│  ├─ 00000000000000000000.log
│  └─ ...
└─ order.events-0/
   └─ ...

Index structure:
├─ Offset Index: offset → file position
│  ├─ [0, 0]        (first message)
│  ├─ [10000, 5MB]  (offset 10k at 5MB)
│  └─ [20000, 10MB] (offset 20k at 10MB)
└─ Time Index: timestamp → offset
   ├─ [1710700000, 0]
   ├─ [1710700100, 600]
   └─ [1710700200, 1200]
```

### Offset Management

```
Consumer group offset tracking:

Topic: __consumer_offsets (internal Kafka topic)
├─ Partition 0: Consumer groups hashed to this partition
│  ├─ Group: notification-service
│  │  ├─ user.events-0: offset 5000000
│  │  ├─ user.events-1: offset 4999999
│  │  ├─ user.events-2: offset 5000001
│  │  └─ ...
│  └─ Group: analytics-service
│     ├─ user.events-0: offset 3000000
│     └─ ...
└─ Partition 1: Other consumer groups
```

---

## 5. High-Level Design

### Architecture Diagram

```
┌──────────────────────────────────────────────────────────┐
│                 Producer Applications                     │
│  (Payment Service, Auth Service, User Service, etc.)     │
└──────────────┬───────────────────────────────────────────┘
               │
         ┌─────▼────────────┐
         │  Producer Client │
         │  • Batching      │
         │  • Compression   │
         │  • Partitioning  │
         └─────┬────────────┘
               │
    ┌──────────┴──────────┬──────────────┬──────────────┐
    │                     │              │              │
┌───▼──────┐      ┌──────▼─────┐  ┌────▼────────┐  ┌──▼──────────┐
│ Broker 1 │      │ Broker 2   │  │ Broker 3    │  │ Broker N... │
│ (Leader) │      │ (Follower) │  │ (Follower)  │  │             │
│          │      │            │  │             │  │             │
│ partition│◄────►│ partition  │◄─┤ partition  │  │ partition   │
│ replica  │      │ replica    │  │ replica     │  │ replica     │
└───┬──────┘      └────────────┘  └─────────────┘  └─────────────┘
    │
    │ (In-Sync Replicas: ISR)
    │
    ├─ Committed offset: Acked by all ISR
    ├─ LEO (Log End Offset): Latest message
    └─ HWM (High Water Mark): Min offset across ISR

    │
    ├──────────┬──────────┬──────────┐
    │          │          │          │
┌───▼──────┐  │  ┌──────▼──────┐   │   ┌─────────────────┐
│ Consumer │  │  │  Consumer   │   │   │ Consumer Group: │
│ Group 1: │  │  │  Group 2:   │   │   │ notification-.. │
│ notif-   │  │  │ analytics-  │   │   │                 │
│service   │  │  │ service     │   │   │ ┌──────────┐    │
│          │  │  │             │   │   │ │Consumer 1│◄───┤─ Partition [0,3]
│┌────────┐│  │  │ ┌─────────┐ │   │   │ └──────────┘    │
││Consumer││  │  │ │Consumer │ │   │   │ ┌──────────┐    │
││1       │├──┘  │ │1       │ │   │   │ │Consumer 2│◄───┤─ Partition [1,4]
│└────────┘│     │ └─────────┘ │   │   │ └──────────┘    │
│┌────────┐│     │ ┌─────────┐ │   │   │ ┌──────────┐    │
││Consumer│├─────┬─│Consumer │ │   │   │ │Consumer 3│◄───┤─ Partition [2,5]
││2       ││     │ │2       │ │   │   │ └──────────┘    │
│└────────┘│     │ └─────────┘ │   │   │                 │
│          │     │             │   │   └─────────────────┘
└──────────┘     └─────────────┘   │
                                    │
                                    └─ Partitions: 0-9 (10 total)
                                       Partition assignment:
                                       Group1: [0,1,2,3] / Group2: [0,1] / GroupN: [0-9]

    │
    ├─ ZooKeeper (Metadata)
    │  ├─ Broker registry
    │  ├─ Topic configuration
    │  ├─ Consumer group state
    │  └─ Leader election
    │
    └─ Schema Registry (Optional)
       ├─ Avro schemas
       ├─ Protobuf definitions
       └─ Schema versioning
```

### Component Table

| Component | Purpose | Scale | Notes |
|-----------|---------|-------|-------|
| Broker Cluster | Store and serve messages | 10-100 brokers | Multi-datacenter possible |
| Producer Client | Publish messages | 1M TPS | Handles batching, compression |
| Consumer Client | Subscribe and consume | Unlimited consumers | Horizontal scale via groups |
| ZooKeeper | Metadata coordination | 3-5 ensemble | Broker election, topic config |
| Schema Registry | Schema management | Single cluster | Optional; for Avro/Protobuf |
| Connect | External integrations | Scalable cluster | Source/sink connectors |

### Core Workflow with Mermaid Sequence Diagram

```mermaid
sequenceDiagram
    actor Producer as Payment Service
    participant ProdCli as Producer Client
    participant Broker1 as Broker 1 (Leader)
    participant Broker2 as Broker 2 (Follower)
    participant Broker3 as Broker 3 (Follower)
    participant ZK as ZooKeeper
    participant Consumer as Notification Service

    Producer->>ProdCli: send(topic: payment.completed, key: user_123, value: {...})
    ProdCli->>ProdCli: Batch message (linger_ms: 10)
    ProdCli->>ProdCli: Serialize value (JSON)
    ProdCli->>ProdCli: Hash key → partition 3
    ProdCli->>ProdCli: Compress batch (snappy)

    ProdCli->>Broker1: ProduceRequest (partition 3, batch)
    Note over Broker1: Append to log (offset 5000000)
    Broker1->>Broker1: Write to disk + memory buffer

    par Replication
        Broker1->>Broker2: Replicate batch (offset 5000000)
        Broker2->>Broker2: Write to disk
        Broker2-->>Broker1: Ack (copied)

        Broker1->>Broker3: Replicate batch (offset 5000000)
        Broker3->>Broker3: Write to disk
        Broker3-->>Broker1: Ack (copied)
    end

    Broker1->>Broker1: Update HWM (all ISR acked)
    Broker1-->>ProdCli: ProduceResponse (offset: 5000000, acks: 3)
    ProdCli-->>Producer: Callback (success)

    Consumer->>Consumer: Poll every 100ms

    Consumer->>Broker1: FetchRequest (partition 3, offset 5000000)
    Broker1->>Broker1: Check offset >= HWM (committed offset)
    Broker1-->>Consumer: FetchResponse (batch of 500 messages, offsets 5000000-5000499)

    Consumer->>Consumer: Process messages (send push notifications)
    Consumer->>Consumer: Deserialize, extract user_id, amount
    Consumer->>Consumer: For each message: send notification (async)

    Consumer->>Broker1: OffsetCommitRequest (partition 3, offset 5000500)
    Broker1->>ZK: Update consumer group offset
    ZK-->>Broker1: Ack
    Broker1-->>Consumer: OffsetCommitResponse (success)
    Consumer->>Consumer: Continue polling...
```

### Workflow Steps

1. **Message Creation**: Producer creates ProducerRecord with topic, key, value
2. **Batching**: Producer client batches messages (waits up to 10ms for batch to fill)
3. **Serialization**: Value serialized to bytes (JSON, Avro, Protobuf)
4. **Partitioning**: Key hashed to determine partition (e.g., hash("user_123") % 10 = partition 3)
5. **Compression**: Batch compressed using snappy/gzip to reduce size
6. **Send to Broker**: ProduceRequest sent to partition leader (Broker 1)
7. **Log Append**: Broker 1 appends batch to partition log, assigns offset (5000000)
8. **Disk Write**: Written to disk + memory buffer for persistence
9. **Replication**: Broker 1 replicates batch to followers (Broker 2, 3) in parallel
10. **Acknowledgment**: Broker 1 waits for acks from all in-sync replicas (ISR)
11. **Response**: ProduceResponse returns offset to producer
12. **Consumer Poll**: Consumer polls for new messages (every 100ms)
13. **Fetch**: FetchRequest sent to broker for partition at last committed offset
14. **Message Delivery**: Batch of messages returned to consumer
15. **Processing**: Consumer processes messages (e.g., send push notification)
16. **Offset Commit**: Consumer commits offset to indicate successful processing
17. **Persistence**: Offset stored in __consumer_offsets topic (replicated)

---

## 6. Deep Dive

### Component 1: Partitioning & Load Distribution

#### Partition Assignment Strategy

```
Problem: 10 partitions, 1M msgs/sec, distribute across brokers

Key Hashing:
├─ user_123 → hash(user_123) % 10 = partition 3
├─ user_456 → hash(user_456) % 10 = partition 5
├─ user_789 → hash(user_789) % 10 = partition 3 (same as user_123)
└─ All messages from same user go to same partition (preserves order)

Load Distribution:
├─ If 1M msgs/sec, each partition gets ~100k msgs/sec
├─ If messages uniformly hashed: Even distribution
└─ If skewed keys: Hot partitions (e.g., celebrity user)

Mitigation for hot partitions:
├─ Add sub-partitions to hot topics (increase from 10 to 20)
├─ Use round-robin for certain keys (no ordering guarantee)
└─ Create dedicated topic for high-volume producers
```

#### Partition Rebalancing

```
Scenario: Consumer group scaling

Step 1: Trigger rebalance
├─ New consumer joins group
├─ Group coordinator (broker) detects
└─ Signal all consumers to stop

Step 2: Revoke partitions
├─ Each consumer stops consuming
├─ Commits final offset
└─ Rebalancing listener called

Step 3: Assign partitions
├─ Broker re-partitions assignments
├─ Uses strategy: RoundRobin, Range, Sticky, or Custom
└─ New assignments sent to all consumers

Step 4: Resume
├─ Each consumer resumes from committed offset
├─ Rebalancing listener called with new assignments
└─ Offset tracking reset

Duration: 5-10 seconds (stop-the-world impact)
```

#### Trade-offs

| Strategy | Pros | Cons | When to Use |
|----------|------|------|------------|
| **RoundRobin** | Even distribution | May cause imbalance with scaling | Balanced load, simple |
| **Range** | Preserve order, minimize shuffle | Uneven distribution | Time-series data |
| **Sticky** | Minimize partition movement | Complex | Minimize rebalance impact |
| **Custom** | Full control | Complex to implement | Specific requirements |

**Choice: Sticky rebalancing (minimize partition churn on consumer scaling)**

### Component 2: Exactly-Once Semantics (EOS)

#### Semantics Comparison

```
At-most-once:
├─ Message may be lost
├─ Implementation: No commit on successful process
└─ Use case: Metrics, logs where loss acceptable

At-least-once:
├─ Message processed ≥1 times
├─ Duplicate processing possible
├─ Implementation: Commit after processing
└─ Use case: Most applications (with idempotent processing)

Exactly-once:
├─ Message processed exactly 1 time
├─ Requires transactional guarantees
├─ Implementation: Atomic commit (offset + processing)
└─ Use case: Financial transactions, inventory updates

Kafka EOS Implementation:
├─ Idempotent Producer: same producer_id + sequence number
├─ Transactional writes: Atomic batch commit
└─ Isolation Level: Read_Committed (see only committed messages)
```

#### Exactly-Once Producer Code

```java
Properties props = new Properties();
props.put("bootstrap.servers", "localhost:9092");
props.put("transactional.id", "payment-processor-1"); // Producer ID
props.put("enable.idempotence", true);               // Enable idempotence
props.put("acks", "all");

KafkaProducer<String, String> producer = new KafkaProducer<>(props);

// Begin transaction
producer.beginTransaction();

try {
  for (Order order : orders) {
    ProducerRecord<String, String> record =
      new ProducerRecord<>("payment.completed", order.getId(), order.toJSON());
    producer.send(record);
  }

  // All messages sent, commit atomically
  producer.commitTransaction();
} catch (Exception e) {
  // Rollback: discard all messages
  producer.abortTransaction();
}
```

#### Trade-offs

| Approach | Latency | Throughput | Complexity | When to Use |
|----------|---------|-----------|-----------|------------|
| **At-most-once** | <1ms | Max | Simple | Metrics, analytics |
| **At-least-once** | <10ms | High | Medium | Most applications |
| **Exactly-once** | 50-200ms | Low-Med | High | Financial, inventory |

**Choice: At-least-once by default + idempotent consumer for EOS where needed**

### Component 3: Consumer Lag & Performance Monitoring

#### Lag Metrics

```
Lag = HWM (broker) - CommittedOffset (consumer)

Healthy lag: < 1 second (consumer catching up)
Normal lag: 1-60 seconds (consumer processing)
Unhealthy lag: > 5 minutes (consumer stalled)

Monitoring:
├─ Lag per partition
├─ Lag per consumer
├─ Max lag in group
└─ Alert if: max_lag > 5 min OR lag increasing

Example:
Topic: user.events, Partition 3
├─ HWM (latest): offset 5000000
├─ Consumer 1 offset: 4950000
├─ Lag: 50000 messages / (100k msg/sec) = 0.5 sec (healthy)
```

#### Performance Optimization

```
Throughput bottlenecks:
1. Batch size too small (default 500 messages)
   → Increase max.poll.records (500 → 5000)
   → Result: 10x throughput increase, higher latency

2. Processing slow (40ms per message)
   → Use thread pool for async processing
   → Manually commit offsets (not auto-commit)
   → Result: 2-3x throughput, async error handling

3. Network latency (100ms round-trip)
   → Batch messages on producer (linger_ms: 100)
   → Use compression (snappy)
   → Result: 20x throughput, 100ms additional latency

Tuning for latency:
├─ linger_ms: 0 (send immediately)
├─ batch.size: 1 (send as soon as possible)
└─ Result: <10ms latency, lower throughput
```

---

## 7. Scalability & Performance

### Horizontal Scaling

#### Add Brokers
```
Current: 10 brokers, 1M msgs/sec (100k per broker)
Scaling to: 20 brokers (50k per broker)

Steps:
1. Add 10 new brokers to cluster
2. ZooKeeper updates broker list
3. Trigger partition rebalancing
4. Broker leadership redistributed
5. Monitor for rebalance storms (prefer gradual 1-2 brokers/day)

Rebalancing cost:
├─ Throughput: -20% during rebalance
├─ Duration: 5-30 minutes (depending on data)
└─ Recovery: Full throughput after rebalance
```

#### Partition Scaling
```
Current: 10 partitions per topic
Need to scale: 100k msgs/sec (need 1k partitions for 100 msg/sec per partition)

Steps:
1. Create new topic with 1k partitions
2. Dual-write: producers write to both old + new topics
3. Consumers gradually switch to new topic
4. Deprecate old topic (7-day retention)

Note: Cannot directly increase partition count; must migrate
```

### Query Optimization

#### Offset Lookups

```
Problem: Consumer seeks to specific timestamp
Timestamp: 2026-03-17T10:00:00Z

Naive: Scan all offsets linearly (slow)
Optimized: Use time index
├─ Time index: 2026-03-17T10:00:00Z → offset 4950000
├─ Result: O(1) lookup instead of O(n)
└─ Response: < 1ms

Configuration:
├─ log.message.timestamp.type: CreateTime (default)
├─ log.index.interval.bytes: 4096 (create index every 4KB)
```

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios

| Failure | Impact | Detection | Recovery | RTO |
|---------|--------|-----------|----------|-----|
| **Broker Down** | Partition unavailable if leader | Controller detects | Elect new leader | 30s |
| **All Brokers Down** | Cluster unavailable | Health check fails | Manual cluster restart | Minutes |
| **Disk Failure** | Broker data loss | Disk I/O error | Broker reassignment | 5-10 min |
| **Network Partition** | Split brain (2 clusters) | Heartbeat lost | Minority partition stops | 30s |
| **ZooKeeper Down** | Metadata unavailable | Connection failed | Failover to replica | 10-30s |
| **Consumer Lag** | Messages stuck | Offset not advancing | Manual intervention | Varies |

### Durability Guarantees

```
Replication factor: 3 (production standard)

Write guarantee:
├─ acks=all: Wait for all in-sync replicas (ISR)
├─ ISR: List of brokers that are current with leader
└─ Durability: Zero loss if < 2 brokers down simultaneously

In-Sync Replicas (ISR):
├─ Replica must have replicated leader's data
├─ Lag threshold: replica.lag.time.max.ms = 10s
├─ If replica exceeds lag: Removed from ISR
└─ Minimum ISR: 2 (configurable)

Failure scenario:
├─ Leader down: Follower with max offset becomes leader
├─ 2 followers down: Leader continues (but reduced ISR)
└─ Guarantee: Zero loss with this setup
```

### High Availability

```
Cluster setup:
├─ 10 brokers across 3 datacenters (4-3-3)
├─ ZooKeeper 5 ensemble (3-1-1)
├─ Replication factor: 3 (one replica per datacenter)
└─ Target: Survive 1 datacenter failure

Leader election:
├─ Controller: Broker responsible for leader election
├─ ZooKeeper watches broker status
├─ On broker failure: Controller re-elects partition leaders
├─ Duration: <30 seconds
└─ Alternative brokers become leaders
```

---

## 9. Monitoring & Observability

### Key Metrics

| Category | Metric | Target | Alert |
|----------|--------|--------|-------|
| **Throughput** | Messages/sec | 1M TPS | <900k TPS |
| | Bytes/sec | 1 GB/sec | <800 MB/sec |
| **Latency** | Produce latency p99 | <100ms | >200ms |
| | Consume latency p99 | <100ms | >200ms |
| **Availability** | Broker availability | 99.99% | <99.9% |
| | Partition availability | 100% | Any down |
| **Durability** | Replication lag | <1s | >5s |
| | ISR size | 3 | <2 |
| **Consumer** | Consumer lag | <1s | >5 min |
| | Consumer lag max | <1s | >10 min |
| **Disk** | Disk usage % | 70% | >80% |
| | Segment deletion time | <5s | >30s |

### Logging & Tracing

```
Log aggregation:
├─ Broker logs: /var/log/kafka/server.log
├─ Consumer logs: Application logs with offset tracking
└─ ELK stack: Elasticsearch for centralized logging

Structured logging:
{
  "timestamp": "2026-03-17T10:00:00Z",
  "level": "INFO",
  "broker_id": 1,
  "topic": "user.events",
  "partition": 3,
  "offset": 5000000,
  "replicas": [1, 2, 3],
  "isr": [1, 2, 3],
  "event": "partition_leader_elected"
}

Distributed tracing:
├─ Trace ID: passed through Kafka headers
├─ Span: producer.send, broker.write, consumer.process
└─ Tool: Jaeger/Zipkin for visualization
```

---

## 10. Trade-offs & Alternatives

### Architecture Decisions

| Decision | Chosen | Alternative 1 | Alternative 2 | Rationale |
|----------|--------|---|---|--|
| **Replication** | 3-way replicas | 2-way replicas | No replication | Balance durability + overhead |
| **Compression** | Snappy | Gzip | LZ4 | Good speed/ratio; CPU efficient |
| **Offset Storage** | __consumer_offsets | External DB | ZooKeeper | Built-in, replicated, scalable |
| **Message Format** | JSON + Schema Registry | Avro | Protobuf | Flexible schema evolution |
| **Coordination** | ZooKeeper → KRaft | KRaft | Stand-alone | KRaft modern (but not yet stable) |

### Consistency vs. Throughput Trade-off

| Setting | Throughput | Latency | Durability | Notes |
|---------|-----------|---------|-----------|-------|
| **acks=1** | Max (no wait) | <5ms | Loss risk (1 broker) | Fast but risky |
| **acks=all, ISR≥2** | Med (wait for 2) | <50ms | Strong (2 replica) | Balanced; 3-way replication |
| **acks=all, ISR≥3** | Min (wait for 3) | <100ms | Very strong | Slow but safe; not typical |

**Choice: acks=all with ISR≥2 (balance speed + durability)**

---

## 11. Summary

Apache Kafka is a distributed message queue designed for 1M+ messages/second throughput with zero message loss, strong ordering guarantees within partitions, and horizontal scalability across tens of brokers. The architecture uses partition replication (3-way default) for durability, ISR (in-sync replicas) to track which brokers are current, and ZooKeeper for coordination. Producers batch and compress messages before sending to partition leaders; followers replicate asynchronously but wait for acks from ISR before confirming to producer. Consumers organize into groups with automatic partition assignment and offset management in __consumer_offsets topic. Key optimizations include composite indexing for offset lookups, snappy compression (20x ratio), and consumer lag monitoring. Exactly-once semantics available via transactional APIs for critical applications, though at-least-once with idempotent processing is standard. Failures handled through automatic leader election (sub-minute RTO) and broker replacement without data loss (with replication=3).

---

## 12. References

- Apache Kafka Documentation: https://kafka.apache.org/documentation/
- Kafka Design and Architecture: https://kafka.apache.org/intro
- LinkedIn Kafka: https://engineering.linkedin.com/blog/2019/apache-kafka-trillion-messages
- Confluent Blog: https://www.confluent.io/blog/
- Exactly-Once Semantics in Kafka: https://kafka.apache.org/documentation/#consumerconfigs_isolation.level
- Kafka Performance Tuning: https://engineering.linkedin.com/blog/2015/tuning-kafkas-performance
- Distributed Systems Consistency: https://martin.kleppmann.com/papers/
