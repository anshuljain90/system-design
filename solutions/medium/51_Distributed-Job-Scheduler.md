# System Design: Distributed Job Scheduler (Apache Airflow / Celery)

## 1. Requirements Clarification

### Functional Requirements (FRs)
1. **Job Definition**: Define jobs/tasks with dependencies (DAGs)
2. **Scheduling**: Schedule jobs at specific times (cron, one-time, recurring)
3. **Execution**: Execute jobs across a cluster of workers
4. **Monitoring**: Track job status, logs, metrics in real-time
5. **Retry Logic**: Automatic retry on failure with backoff
6. **Dependency Management**: Handle complex task dependencies and parallelize
7. **Job History**: Complete audit trail of job executions
8. **Alerts & Notifications**: Alert on job failure, success, or timeout
9. **SLA Tracking**: Monitor SLA compliance (e.g., complete by 9 AM)
10. **Backfill**: Rerun jobs for past date ranges
11. **Multi-tenant**: Isolate jobs by project/team
12. **Webhook Integration**: Trigger external systems on job events

### Non-Functional Requirements (NFRs)
- **Reliability**: 99.95% uptime, no job loss
- **Throughput**: Support 100,000+ scheduled jobs
- **Latency**: Job starts within 5 minutes of scheduled time
- **Scalability**: Horizontal scaling (100+ workers)
- **Consistency**: Exactly-once job execution (no duplicates)
- **Security**: RBAC, audit logging, encryption
- **Observability**: Full logging, tracing, metrics
- **Storage**: Handle job metadata (DAG definitions, logs) across large deployments
- **Resource Management**: Support CPU/memory constraints per job

### Out of Scope
- Real-time stream processing (see Kafka Streams, Flink)
- Batch database operations (focus on general job scheduling)
- Cost optimization (billing, chargebacks)
- Multi-cloud federation
- ML pipeline orchestration (MLflow/Kubeflow details)

---

## 2. Back-of-the-Envelope Estimation

### Scale & Traffic
- **Scheduled Jobs**: 100,000 active jobs
- **Daily executions**: 500,000 job runs (5 avg per job)
- **Peak concurrent jobs**: 1,000 jobs executing simultaneously
- **Job duration**: Average 5 minutes (range: 1 second to 24 hours)
- **Retries**: 10% jobs fail, 80% of those succeed on retry
- **Workers**: 500 worker nodes
- **Jobs per worker**: 2 concurrent jobs (5-minute avg = 60 jobs/day per worker)

### Storage Estimation

**Metadata:**
- **Job definitions (DAGs)**: 100k jobs * 5 KB = 500 MB
- **Job runs**: 500k runs/day * 30 days * 2 KB = 30 GB
- **Execution logs**: 500k runs * 1 MB avg logs = 500 GB/month (compress to 50 GB)
- **Metrics**: 500k runs * 100 events * 500 B = 25 GB/month

**Total storage:**
- Hot (current month): 100 GB
- Warm (6 months): 600 GB
- Cold (archive): 5 TB

### Throughput Analysis

**Scheduling:**
```
Jobs to schedule per day: 500k
├─ Peak scheduling window: 6 AM - 6 PM (12 hours)
├─ RPS: 500k / (12 * 3600) = 11.6 RPS
└─ Bottleneck: Not scheduling; it's job execution
```

**Job Execution:**
```
Peak concurrent: 1,000 jobs
├─ Average duration: 5 minutes
├─ Throughput: 1,000 jobs * 12 completions/hour = 12k jobs/hour
└─ Storage write: 12k jobs * 1MB logs = 12 GB/hour
```

### Bandwidth

```
Logs streaming:
├─ 1,000 concurrent jobs * 100 KB/min logs = 100 GB/min = 1.67 GB/sec
├─ Aggregated: 100 jobs streaming at once (avg) = 10 GB/sec for logs

Control traffic:
├─ Job heartbeat: 1,000 jobs * 1 KB * 10/min = 166 KB/sec
├─ Status updates: 1,000 jobs * 500 B * 2/min = 16 KB/sec
└─ Total: ~200 KB/sec (negligible)
```

### Cache Requirements

- **Job metadata**: 100k jobs * 5 KB = 500 MB
- **Current executions**: 1k jobs * 10 KB = 10 MB
- **Worker status**: 500 workers * 1 KB = 500 KB
- **Schedule cache**: 100k jobs * 200 B = 20 MB

**Total cache**: < 1 GB in Redis

---

## 3. API Design

### Core Endpoints

#### Define Job (DAG)
```
POST /v1/dags
Request:
{
  "dag_id": "daily_etl",
  "owner": "data_team",
  "description": "Daily ETL pipeline",
  "schedule": "0 2 * * *",              // 2 AM daily (cron)
  "start_date": "2026-01-01",
  "end_date": "2026-12-31",             // Optional
  "tags": ["production", "data"],
  "catchup": true,                      // Backfill missing runs
  "max_active_runs": 1,                 // Max parallel runs
  "default_retry_policy": {
    "max_retries": 3,
    "retry_delay_minutes": 5,
    "exponential_backoff": true
  },
  "tasks": [
    {
      "task_id": "extract_data",
      "operator": "PostgresOperator",
      "sql": "SELECT * FROM raw_data",
      "pool": "default",
      "priority": 100
    },
    {
      "task_id": "transform_data",
      "operator": "PythonOperator",
      "python_callable": "my_module.transform",
      "dependencies": ["extract_data"],
      "timeout_minutes": 30
    },
    {
      "task_id": "load_data",
      "operator": "S3Operator",
      "bucket": "data-lake",
      "dependencies": ["transform_data"]
    }
  ]
}

Response:
{
  "dag_id": "daily_etl",
  "version": 1,
  "created_at": 1710700000,
  "status": "active"
}
```

#### Trigger Job Run
```
POST /v1/dags/{dag_id}/runs
Request:
{
  "execution_date": "2026-03-17T02:00:00Z",
  "run_id": "scheduled_20260317_0200",
  "conf": {
    "env": "production",
    "database": "prod_db"
  }
}

Response:
{
  "run_id": "scheduled_20260317_0200",
  "dag_id": "daily_etl",
  "execution_date": "2026-03-17T02:00:00Z",
  "status": "queued",
  "created_at": 1710700000,
  "scheduled_start": "2026-03-17T02:00:00Z"
}
```

#### Get Job Status
```
GET /v1/dags/{dag_id}/runs/{run_id}

Response:
{
  "run_id": "scheduled_20260317_0200",
  "dag_id": "daily_etl",
  "status": "running",                  // queued, running, success, failed
  "execution_date": "2026-03-17T02:00:00Z",
  "start_time": "2026-03-17T02:05:32Z",
  "end_time": null,
  "duration_seconds": 327,
  "tasks": [
    {
      "task_id": "extract_data",
      "status": "success",
      "start_time": "2026-03-17T02:05:32Z",
      "end_time": "2026-03-17T02:10:00Z",
      "duration_seconds": 268,
      "retries": 0,
      "log_url": "https://scheduler.example.com/logs/daily_etl/scheduled_20260317_0200/extract_data"
    },
    {
      "task_id": "transform_data",
      "status": "running",
      "start_time": "2026-03-17T02:10:01Z",
      "end_time": null,
      "duration_seconds": 59,
      "retries": 0,
      "log_url": "https://scheduler.example.com/logs/daily_etl/scheduled_20260317_0200/transform_data"
    },
    {
      "task_id": "load_data",
      "status": "upstream_failed",       // Can't run (dependency failed)
      "start_time": null,
      "duration_seconds": 0
    }
  ]
}
```

#### Get Logs
```
GET /v1/dags/{dag_id}/runs/{run_id}/tasks/{task_id}/logs?offset=0&limit=1000

Response:
{
  "task_id": "transform_data",
  "logs": "[2026-03-17 02:10:01] Starting transform_data task\n[2026-03-17 02:10:02] Loading data from S3...\n...",
  "has_more": true,
  "offset": 1000
}
```

#### Retry Failed Task
```
POST /v1/dags/{dag_id}/runs/{run_id}/tasks/{task_id}/retry
Request: {}

Response:
{
  "task_id": "transform_data",
  "retry_count": 1,
  "status": "queued"
}
```

#### List Jobs
```
GET /v1/dags?owner=data_team&tags=production&limit=50

Response:
{
  "dags": [
    {
      "dag_id": "daily_etl",
      "owner": "data_team",
      "schedule": "0 2 * * *",
      "created_at": 1710700000,
      "last_run": "2026-03-17T02:00:00Z",
      "last_status": "success"
    }
  ],
  "total": 150,
  "limit": 50,
  "offset": 0
}
```

---

## 4. Data Model / Schema Design

### Database Choice: PostgreSQL (primary) + MongoDB (logs)
- **PostgreSQL**: DAG definitions, job runs, task status (ACID, transactional)
- **MongoDB**: Job logs (append-only, flexible schema, sharded by run_id)
- **Redis**: Cache for schedules, current executions
- **S3/Object Storage**: Log files, artifacts

### Core Tables

#### dags
```sql
CREATE TABLE dags (
  dag_id VARCHAR(255) PRIMARY KEY,
  owner VARCHAR(255) NOT NULL,
  description TEXT,
  schedule_interval VARCHAR(50),        -- Cron expression
  start_date DATE NOT NULL,
  end_date DATE,
  is_paused BOOLEAN DEFAULT FALSE,
  catchup BOOLEAN DEFAULT TRUE,         -- Backfill past runs
  max_active_runs INT DEFAULT 1,
  default_view VARCHAR(50),             -- graph, tree, calendar
  orientation VARCHAR(10),              -- LR, TB
  tags JSONB,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  INDEX idx_owner (owner),
  INDEX idx_schedule (schedule_interval)
);
```

#### dag_versions
```sql
CREATE TABLE dag_versions (
  version_id BIGINT PRIMARY KEY AUTO_INCREMENT,
  dag_id VARCHAR(255) NOT NULL,
  version INT NOT NULL,
  dag_definition JSONB NOT NULL,       -- Full DAG JSON
  code_hash VARCHAR(64),                -- SHA256 of definition
  created_at TIMESTAMP DEFAULT NOW(),
  FOREIGN KEY (dag_id) REFERENCES dags(dag_id),
  INDEX idx_dag_version (dag_id, version DESC),
  UNIQUE (dag_id, version)
);
```

#### dag_runs
```sql
CREATE TABLE dag_runs (
  run_id VARCHAR(255) PRIMARY KEY,
  dag_id VARCHAR(255) NOT NULL,
  execution_date TIMESTAMP NOT NULL,   -- Logical run date
  start_date TIMESTAMP,
  end_date TIMESTAMP,
  duration_seconds INT,
  status VARCHAR(20),                   -- queued, running, success, failed
  conf JSONB,                           -- User config
  external_trigger BOOLEAN DEFAULT FALSE,
  is_backfill BOOLEAN DEFAULT FALSE,
  try_number INT DEFAULT 1,
  created_at TIMESTAMP DEFAULT NOW(),
  FOREIGN KEY (dag_id) REFERENCES dags(dag_id),
  INDEX idx_dag_status (dag_id, status),
  INDEX idx_execution_date (dag_id, execution_date DESC),
  INDEX idx_start_date (start_date DESC),
  UNIQUE (dag_id, execution_date)
);
```

#### task_instances
```sql
CREATE TABLE task_instances (
  task_id VARCHAR(255) NOT NULL,
  run_id VARCHAR(255) NOT NULL,
  dag_id VARCHAR(255) NOT NULL,
  try_number INT NOT NULL DEFAULT 1,
  start_date TIMESTAMP,
  end_date TIMESTAMP,
  duration_seconds INT,
  state VARCHAR(20),                    -- queued, running, success, failed, upstream_failed
  log_file_path VARCHAR(512),           -- S3 path
  executor_config JSONB,
  pool_slots INT DEFAULT 1,             -- Resource slots used
  priority_weight INT,
  queue VARCHAR(50) DEFAULT 'default',
  operator VARCHAR(255),
  created_at TIMESTAMP DEFAULT NOW(),
  PRIMARY KEY (run_id, task_id, try_number),
  FOREIGN KEY (run_id) REFERENCES dag_runs(run_id),
  INDEX idx_state (state),
  INDEX idx_dag_task (dag_id, task_id),
  INDEX idx_end_date (end_date DESC)
);
```

#### task_dependencies
```sql
CREATE TABLE task_dependencies (
  upstream_task_id VARCHAR(255) NOT NULL,
  downstream_task_id VARCHAR(255) NOT NULL,
  dag_id VARCHAR(255) NOT NULL,
  created_at TIMESTAMP DEFAULT NOW(),
  PRIMARY KEY (dag_id, upstream_task_id, downstream_task_id),
  FOREIGN KEY (dag_id) REFERENCES dags(dag_id),
  INDEX idx_downstream (dag_id, downstream_task_id)
);
```

#### workers
```sql
CREATE TABLE workers (
  worker_id VARCHAR(255) PRIMARY KEY,
  hostname VARCHAR(255),
  status VARCHAR(20),                   -- idle, busy, offline
  cpu_cores INT,
  memory_gb INT,
  current_tasks INT DEFAULT 0,
  max_tasks INT DEFAULT 2,
  pool VARCHAR(50),                     -- Resource pool
  last_heartbeat TIMESTAMP DEFAULT NOW(),
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  INDEX idx_status (status),
  INDEX idx_pool (pool)
);
```

#### job_sla
```sql
CREATE TABLE job_sla (
  sla_id BIGINT PRIMARY KEY AUTO_INCREMENT,
  dag_id VARCHAR(255) NOT NULL,
  task_id VARCHAR(255),                 -- Optional; null for DAG-level SLA
  sla_duration_minutes INT NOT NULL,
  owner_email VARCHAR(255),
  created_at TIMESTAMP DEFAULT NOW(),
  FOREIGN KEY (dag_id) REFERENCES dags(dag_id),
  INDEX idx_dag_task (dag_id, task_id)
);
```

#### log_events (MongoDB)
```
{
  _id: ObjectId(...),
  run_id: "scheduled_20260317_0200",
  task_id: "transform_data",
  dag_id: "daily_etl",
  try_number: 1,
  event_type: "log",                    -- log, metric, heartbeat
  level: "INFO",                        -- DEBUG, INFO, WARNING, ERROR
  message: "Loading 1M rows from database...",
  timestamp: ISODate("2026-03-17T02:10:05Z"),
  extra_info: {
    rows_loaded: 1000000,
    duration_ms: 5000
  },
  indexed: true
}
```

---

## 5. High-Level Design

### Architecture Diagram

```
┌──────────────────────────────────────────────────────┐
│              User (Data Engineer)                     │
│    (UI, API, CLI, Notebook Integration)              │
└──────────────┬───────────────────────────────────────┘
               │
┌──────────────▼──────────────────────────────────────┐
│        Scheduler (Master / Coordinator)              │
│                                                      │
│ • DAG Parser (every 30 sec)                         │
│ • Cron scheduler (trigger jobs at schedule time)    │
│ • Task dependency resolver (topological sort)       │
│ • Queue manager (push tasks to queue)               │
│ • Heartbeat monitor (worker health check)           │
│ • Backfill handler (rerun past jobs)                │
│ • SLA monitor (alert if job exceeds SLA)            │
└──────────────┬──────────────────────────────────────┘
               │
      ┌────────┴─────────┬─────────────┬──────────────┐
      │                  │             │              │
┌─────▼──────┐   ┌──────▼──────┐ ┌────▼─────┐  ┌────▼──────┐
│   PostgreSQL│   │   Redis    │  │  Message │  │  MongoDB  │
│             │   │   (Cache)  │  │  Queue   │  │  (Logs)   │
│ • DAGs      │   │            │  │ (Celery) │  │           │
│ • Runs      │   │ • Sched    │  │          │  │ • Events  │
│ • Tasks     │   │   cache    │  │ (RabbitMQ
│ • Workers   │   │ • Heartbeat│  │  or Redis)  │ • Audit   │
│ • SLA       │   │            │  │          │  │           │
└─────────────┘   └────────────┘  └──────────┘  └───────────┘
      │                  │             │
      └──────────────────┼─────────────┘
                         │
        ┌────────────────┴────────────────┐
        │                                  │
        │ Message Queue (Job Tasks)        │
        │                                  │
        │ ┌────────────────────────────┐   │
        │ │ Queue: transform_data_q    │   │
        │ │ ├─ Task 1: run_id_123456   │   │
        │ │ ├─ Task 2: run_id_123457   │   │
        │ │ └─ Task 3: run_id_123458   │   │
        │ └────────────────────────────┘   │
        │                                  │
        └──────────────────────────────────┘
               │         │         │
      ┌────────▼──┐  ┌───▼─────┐  ┌────▼──────┐
      │ Worker 1  │  │ Worker 2 │  │ Worker N  │
      │           │  │          │  │           │
      │ CPU: 16   │  │ CPU: 16  │  │ CPU: 16   │
      │ Memory:   │  │ Memory:  │  │ Memory:   │
      │ 128 GB    │  │ 128 GB   │  │ 128 GB    │
      │           │  │          │  │           │
      │ Slots: 2  │  │ Slots: 2 │  │ Slots: 2  │
      │           │  │          │  │           │
      │ ┌─────┐   │  │ ┌─────┐  │  │ ┌─────┐   │
      │ │Task │   │  │ │Task │  │  │ │Task │   │
      │ │Exec │   │  │ │Exec │  │  │ │Exec │   │
      │ └─────┘   │  │ └─────┘  │  │ └─────┘   │
      │           │  │          │  │           │
      │ Heartbeat │  │Heartbeat │  │Heartbeat  │
      │ every 10s │  │every 10s │  │every 10s  │
      └────┬──────┘  └────┬─────┘  └────┬──────┘
           │              │              │
           └──────────────┼──────────────┘
                          │
                   Stream logs to S3
                          │
        ┌─────────────────▼──────────────┐
        │      S3 / Object Storage       │
        │                                │
        │ • Job definitions              │
        │ • Task logs                    │
        │ • Artifacts                    │
        │ • Backups                      │
        └────────────────────────────────┘

Additional Services:

Web UI / API Server:
├─ REST API for DAG/job management
├─ Web dashboard (job status, logs)
└─ Authentication / RBAC

Alerting System:
├─ Email alerts (SLA violations)
├─ Slack webhooks (job failures)
└─ PagerDuty integration (critical jobs)

Monitoring:
├─ Prometheus metrics
├─ Grafana dashboards
└─ ELK stack for logs
```

### Component Table

| Component | Technology | Purpose | Scale |
|-----------|-----------|---------|-------|
| Scheduler | Python/Java | DAG parsing, scheduling, coordination | Single master (HA possible) |
| Worker | Python/Java process | Execute tasks, report status | 500+ workers |
| Queue | RabbitMQ/Redis | Task queue (FIFO, priority) | 1M+ tasks/day |
| Database | PostgreSQL | DAG/run metadata, state | 10k RPS |
| Cache | Redis | Schedule cache, worker heartbeat | 100k ops/sec |
| Logs | MongoDB/S3 | Job logs, immutable audit trail | 1 GB/min ingest |
| UI | React | Dashboard, job management | Web interface |
| API | REST | Job triggering, status queries | 5k RPS |

### Core Workflow with Mermaid Sequence Diagram

```mermaid
sequenceDiagram
    participant Scheduler as Scheduler
    participant Parser as DAG Parser
    participant Redis as Redis Cache
    participant DB as PostgreSQL
    participant Queue as Message Queue
    participant Worker1 as Worker 1
    participant Worker2 as Worker 2
    participant MongoDB as MongoDB
    participant S3 as S3 Logs
    participant Alerter as Alert Service

    activate Scheduler

    Note over Scheduler: Every 30 seconds: Parse DAGs
    Scheduler->>Parser: Parse DAG definitions
    Parser-->>Scheduler: 100k DAGs parsed

    Note over Scheduler: Check which jobs to schedule
    loop For each DAG with schedule_interval
        Scheduler->>Redis: GET schedule:dag_id (cached schedule)
        alt Cache hit
            Redis-->>Scheduler: Next run time: 2026-03-17 02:00:00
        else Cache miss
            Scheduler->>DB: SELECT schedule_interval FROM dags
            DB-->>Scheduler: "0 2 * * *" (2 AM daily)
            Scheduler->>Scheduler: Calculate next run time
            Scheduler->>Redis: SET schedule:dag_id (cache for 24h)
        end

        Note over Scheduler: Check if scheduled time is now
        alt Now >= scheduled_time AND no run exists
            Scheduler->>DB: INSERT dag_runs (status: queued)

            Note over Scheduler: Resolve task dependencies
            Scheduler->>DB: SELECT tasks FROM dag_versions
            Scheduler->>Scheduler: Topological sort (extract_data → transform → load)

            Note over Scheduler: Queue root tasks (no dependencies)
            Scheduler->>Queue: PUSH task_message {run_id, task_id: extract_data}
        end
    end

    Note over Scheduler: Monitor job progress
    Scheduler->>Worker1: Heartbeat check (health)
    Worker1-->>Scheduler: ACK (healthy, 1/2 slots free)

    Scheduler->>Worker2: Heartbeat check (health)
    Worker2-->>Scheduler: ACK (healthy, 0/2 slots free)

    Note over Worker1: Worker 1: Fetch task from queue
    Worker1->>Queue: POLL (block 10s)
    Queue-->>Worker1: Task {run_id, task_id: extract_data, operator: PostgresOperator}

    Note over Worker1: Execute task
    Worker1->>Worker1: Initialize task context
    Worker1->>Worker1: Run PostgresOperator (SELECT * FROM raw_data)

    par Streaming logs
        Worker1->>MongoDB: INSERT log_event (level: INFO, message: "Loaded 1M rows")
        Worker1->>S3: Stream log file (append-only)
    end

    Worker1->>Worker1: Task completes (success)
    Worker1->>DB: UPDATE task_instances SET state=success, end_date=NOW()
    Worker1->>DB: Query task_dependencies WHERE upstream=extract_data
    Worker1->>Queue: PUSH task_message {task_id: transform_data}

    Note over Scheduler: Scheduler detects task completion
    Scheduler->>DB: SELECT state FROM task_instances WHERE run_id
    Scheduler->>Scheduler: Check if all upstream dependencies done

    Note over Worker2: Worker 2: Fetch next task
    Worker2->>Queue: POLL
    Queue-->>Worker2: Task {task_id: transform_data}
    Worker2->>Worker2: Execute Python transformation
    Worker2->>DB: UPDATE task_instances SET state=running

    alt Task fails after 30min
        Worker2->>DB: UPDATE task_instances SET state=failed, try_number=2
        Worker2->>DB: SELECT default_retry_policy FROM dags
        Worker2->>Queue: PUSH task_message (retry, delay 5 min)
        Worker2->>Alerter: Send alert (task_failed)
        Alerter->>Alerter: Email/Slack notification to owner
    else Task succeeds
        Worker2->>DB: UPDATE task_instances SET state=success
        Worker2->>Queue: PUSH task_message {task_id: load_data}
    end

    Note over Scheduler: All tasks complete (DAG run complete)
    Scheduler->>DB: UPDATE dag_runs SET state=success, end_date=NOW()
    Scheduler->>Alerter: Send notification (dag_run_success)

    Note over Scheduler: Check SLA compliance
    Scheduler->>DB: SELECT sla_duration_minutes FROM job_sla WHERE dag_id
    Scheduler->>Scheduler: Calculate: end_date - start_date <= SLA
    alt SLA violated
        Scheduler->>Alerter: Alert: SLA missed by 5 minutes
    end

    deactivate Scheduler
```

### Workflow Steps

1. **DAG Parsing**: Scheduler parses all DAG Python files every 30 seconds
2. **Scheduling Decision**: For each DAG, check if scheduled time has arrived (based on cron)
3. **Run Creation**: If scheduled, create dag_run record with status=queued
4. **Dependency Resolution**: Topologically sort tasks, identify root tasks (no dependencies)
5. **Task Queueing**: Push root tasks to message queue (RabbitMQ/Redis)
6. **Worker Polling**: Workers poll queue for tasks (FIFO with priority)
7. **Task Execution**: Worker fetches task, creates task_instance record with status=running
8. **Log Streaming**: Task logs streamed to MongoDB and S3 in real-time
9. **Task Completion**: On success/failure, update task_instance state
10. **Dependency Trigger**: Scheduler detects completion, queues downstream tasks
11. **Retry Logic**: On failure, check retry policy, queue with exponential backoff
12. **DAG Run Completion**: All tasks done, mark dag_run as success/failed
13. **SLA Check**: Compare actual duration against SLA, alert if violated
14. **Notification**: Send webhook/email to owner on completion

---

## 6. Deep Dive

### Component 1: Task Dependency Resolution & Parallelization

#### Topological Sort for Task Ordering

```
DAG structure:
extract_data (no deps)
  ├─ transform_data (depends: extract_data)
  │   ├─ validate_data (depends: transform_data)
  │   └─ load_data_lake (depends: transform_data)
  └─ load_data_warehouse (depends: extract_data)

Topological sort algorithm:
1. Extract_data: in_degree = 0 (no dependencies)
2. Queue: [extract_data]
3. Process extract_data:
   ├─ Remove from queue
   ├─ Find downstream: [transform_data, load_data_warehouse]
   ├─ Decrement in_degree
   ├─ In_degree[transform_data] = 0, in_degree[load_data_warehouse] = 0
   ├─ Queue: [transform_data, load_data_warehouse]
4. Process in parallel:
   ├─ Transform_data: in_degree = 0 → Queue [validate_data, load_data_lake]
   ├─ Load_data_warehouse: in_degree = 0 → Complete
5. Continue until all tasks queued

Result:
├─ Phase 1: Extract_data
├─ Phase 2: transform_data, load_data_warehouse (parallel)
├─ Phase 3: validate_data, load_data_lake (parallel)
└─ Execution time: 3 phases instead of 5 sequential

Complexity: O(V + E) where V = tasks, E = dependencies
```

#### Dependency Types

```
Linear dependency:
TaskA → TaskB → TaskC
├─ Executes in order
└─ One failure blocks all downstream

Fan-out parallelization:
       ┌─→ Task2
Task1 ─┼─→ Task3
       └─→ Task4
├─ Task1 completes, then Task2-4 run in parallel
└─ Fails one task, but siblings continue (downstream blocked)

Fan-in synchronization:
Task1 ┐
Task2 ├─→ MergeTask
Task3 ┘
├─ All tasks must complete before merge
└─ Used for: combining results, aggregations

Diamond pattern (complex dependency):
    ┌─→ Task2 ┐
Task1        ├─→ Task4
    └─→ Task3 ┘
├─ Task1 runs, then Task2-3 parallel
├─ Both Task2-3 must complete for Task4
└─ Common in ETL pipelines
```

#### Trade-offs

| Approach | Pros | Cons | When to Use |
|----------|------|------|------------|
| **DAG Validation at Parse Time** | Catch errors early | Tight coupling | Production |
| **Lazy Validation at Runtime** | Flexible, quick startup | May fail mid-execution | Development |
| **Manual Task Ordering** | Simple, explicit | Error-prone, hard to scale | Small DAGs (<10 tasks) |
| **Automatic Topological Sort** | Scales to 1000s tasks, detects cycles | Overhead, complexity | Large DAGs, production |

**Choice: Automatic topological sort with cycle detection at DAG parse time**

### Component 2: Retry Policy & Fault Tolerance

#### Exponential Backoff Retry Strategy

```
Configuration:
├─ max_retries: 3 (max attempts)
├─ base_delay: 5 minutes (initial wait)
├─ exponential_backoff: true
└─ max_delay: 2 hours (cap on wait)

Retry timeline for failed task:
├─ Attempt 1 (02:10:00): Starts, fails
├─ Wait: 5 minutes
├─ Attempt 2 (02:15:00): Starts, fails
├─ Wait: 5 * 2 = 10 minutes
├─ Attempt 3 (02:25:00): Starts, fails
├─ Wait: 10 * 2 = 20 minutes (capped at 2h)
├─ Attempt 4 (02:45:00): Starts, fails
├─ No more retries: Mark as FAILED, alert owner

Total duration: 35 minutes (original task + retries)

Probability of success:
├─ Single attempt: p
├─ With 3 retries: 1 - (1-p)^4
├─ Example: p=0.8 (80% success)
│  ├─ Single: 80%
│  └─ With 3 retries: 99.68%

Dynamic retry decision (optional ML):
├─ Classify failure: transient (network), permanent (code bug)
├─ Transient: Retry with exponential backoff
├─ Permanent: Fail immediately, don't retry
```

#### Task SLA & Timeout Management

```
SLA configuration:
├─ task_sla_duration_minutes: 30 (max time to complete)
├─ execution_timeout_minutes: 25 (hard limit on execution)
└─ sla_email: ["owner@company.com"]

Timeline:
├─ 02:00:00: Task starts
├─ 02:25:00: Hit execution_timeout, kill task (hard stop)
├─ 02:25:01: Mark as FAILED (TimedOut)
├─ 02:30:00: SLA time exceeded (task should have been done)
├─ 02:30:01: Send SLA alert email

Configuration per retry:
├─ Retry 1: execution_timeout = 25 min
├─ Retry 2: execution_timeout = 30 min (increase timeout)
├─ Retry 3: execution_timeout = 40 min (give more time)
└─ Reason: Transient issue may take longer to resolve
```

#### Trade-offs

| Approach | Pros | Cons | When to Use |
|----------|------|------|------------|
| **Fixed Delay (5 min)** | Simple, predictable | Inefficient for transient issues | Dev/test |
| **Exponential Backoff** | Adapts to issue duration, reduces load | May wait too long | Production (standard) |
| **Jitter (random)** | Prevents thundering herd | Unpredictable | High-concurrency systems |
| **Circuit Breaker** | Fail fast, prevent cascades | Requires state management | Dependencies (external APIs) |

**Choice: Exponential backoff with jitter + optional circuit breaker**

### Component 3: Worker Pool Management & Resource Allocation

#### Resource Pool & Slots

```
Configuration:
├─ Pool: "default" (slots: 128)
├─ Pool: "gpu" (slots: 4 GPUs)
└─ Pool: "spark" (slots: 16 Spark executors)

Task resource requirements:
├─ Task A: pool="default", pool_slots=1
├─ Task B: pool="gpu", pool_slots=2 (needs 2 GPUs)
└─ Task C: pool="spark", pool_slots=8

Slot allocation:
Default pool (128 slots):
├─ Task A: uses 1 slot (127 remaining)
├─ Task B: needs gpu pool, skip
├─ Task D: uses 2 slots (125 remaining)

GPU pool (4 slots):
├─ Task B: uses 2 slots (2 remaining)
├─ Task E: needs 2 slots, waits (queue: [Task E])

Queue behavior:
├─ Tasks not queued if insufficient slots
├─ Queue:                      Pool: gpu
│  ├─ Task B (2 slots) ←────── 4 / 4 (full)
│  ├─ Task E (2 slots)
│  └─ Task F (1 slot)
└─ When Task B completes: Task E gets scheduled

Priority queue within pool:
├─ Higher priority_weight tasks scheduled first
├─ Task E (priority=100) before Task F (priority=50)
```

#### Worker Scaling

```
Current: 500 workers, avg utilization 60% (500 * 2 slots * 0.6 = 600 tasks)
Peak demand: 1,000 concurrent tasks

Autoscaling decision:
├─ Avg queue depth: 50 tasks
├─ Avg task duration: 5 minutes
├─ Throughput: 200 tasks/min
├─ Required: 1,000 / 200 * 5 = 25 workers minimum
├─ Current: 500 workers
└─ Utilization: 200 / 500 = 40% (scale down)

Scaling policy:
├─ If queue_depth > 100: Add 10% workers (50 new workers)
├─ If avg_utilization < 30%: Remove 10% workers (50 workers)
├─ Cooldown: 5 minutes (prevent flapping)
└─ Min workers: 100, Max workers: 1000

Implementation:
├─ Kubernetes HPA (Horizontal Pod Autoscaler)
├─ Target metric: queue_length / available_slots
└─ Scale adjustment: every 30 seconds
```

---

## 7. Scalability & Performance

### Horizontal Scaling

#### Scheduler Scaling
```
Current: 1 scheduler (single point of failure)
Limitation: Can't handle 1M DAGs efficiently

Scaling approach (Leader-based):
├─ Scheduler 1 (Leader): Parses all DAGs, coordinates
├─ Scheduler 2 (Standby): Monitors leader via ZooKeeper
├─ If leader dies: Scheduler 2 becomes leader (heartbeat timeout)
├─ Failover time: 10-30 seconds

Distributed scheduler (future):
├─ Divide DAGs by hash (sharding)
├─ Scheduler 1: DAGs 0-25k
├─ Scheduler 2: DAGs 25k-50k
├─ Scheduler 3: DAGs 50k-100k
└─ Coordination: Via ZooKeeper for consistency
```

#### Worker Scaling
```
Current: 500 workers (horizontal)
Add: 1 new worker
├─ Register heartbeat with scheduler
├─ Join resource pools ("default", "gpu", etc.)
├─ Poll queue for tasks
└─ Auto-discovery: Scheduler detects in real-time

Horizontal elasticity:
├─ Add workers: 1 sec to start registering
├─ Remove workers: Graceful drain (don't accept new tasks)
└─ Rebalance tasks: Scheduler reassigns from dead worker
```

### Query Optimization

#### Frequent Queries

```sql
-- Query 1: Get running tasks (frequent poll)
SELECT * FROM task_instances
WHERE state = 'running' AND end_date IS NULL;

-- Optimization: Partial index
CREATE INDEX idx_running_tasks ON task_instances (state)
WHERE state = 'running' AND end_date IS NULL;
-- Result: Index-only scan, <10ms

-- Query 2: Get task by run_id (common)
SELECT * FROM task_instances WHERE run_id = ?;
-- Already has PK (run_id, task_id), very fast

-- Query 3: Recent completed tasks (monitoring)
SELECT * FROM task_instances
WHERE end_date >= NOW() - INTERVAL '1 hour'
ORDER BY end_date DESC;

-- Optimization: Partitioning by date
-- Partition by month: task_instances_202603, task_instances_202604
-- Query scans only recent partition
```

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios

| Failure | Impact | Detection | Recovery | RTO |
|---------|--------|-----------|----------|-----|
| **Scheduler Dies** | No new jobs scheduled | Heartbeat lost | Standby takes over | 10-30s |
| **Worker Dies** | Running tasks lost | No heartbeat | Requeue tasks to other workers | 5 min |
| **Queue Down** | Tasks can't be dispatched | Connection error | Failover to standby queue | 1 min |
| **DB Down** | Can't read/write state | Connection timeout | Failover to replica | 30s |
| **Task Timeout** | Long-running task stuck | Timeout exceeded | Kill task, mark as failed | Immediate |
| **Worker Disk Full** | Can't write logs | Disk space error | Rotate old logs, archive | 5 min |

### Consistency & Idempotency

```
Problem: Worker crashes after task completes but before committing offset
Result: Duplicate task execution on restart

Solution: Idempotent tasks
├─ Task must be safe to run multiple times
├─ Example: INSERT IGNORE (skip if exists)
├─ Example: UPDATE (idempotent; same result)
├─ Counter-example: DELETE (bad; idempotent by accident)

Implementation:
├─ Provide task_run_id (unique per attempt)
├─ Database deduplicates on (task_run_id)
└─ Ensures exactly-once semantics

Exactly-once guarantee:
├─ Task executes on Worker 1
├─ DB commit succeeds
├─ Worker 1 crashes before offset update
├─ Task rerun on Worker 2
├─ DB deduplicates (same task_run_id)
└─ No duplicate work
```

---

## 9. Monitoring & Observability

### Key Metrics

| Metric | Target | Alert |
|--------|--------|-------|
| **Scheduling** | Lag from scheduled to start | <5 min | >10 min |
| | DAG parse time | <5 sec | >10 sec |
| **Execution** | Tasks executing concurrently | 1k | >2k (resource exhaustion) |
| | Task success rate | 99% | <98% |
| | Task failure rate | 1% | >2% |
| **Latency** | Task start to completion p50 | 5 min | - |
| | Task completion p99 | 30 min | >60 min |
| **Resources** | Worker utilization % | 70% | >90% (add workers) |
| | Queue depth | <100 tasks | >500 (backlog) |
| **Database** | Query latency p95 | <50ms | >100ms |
| | Active connections | 50% | >80% |

---

## 10. Trade-offs & Alternatives

| Decision | Chosen | Alternative 1 | Alternative 2 | Rationale |
|----------|--------|---|---|--|
| **Queue Type** | RabbitMQ/Celery | Kafka | Custom queue | RabbitMQ simpler for job scheduling |
| **DAG Syntax** | Python (Airflow) | YAML (Prefect) | SQL | Python flexible for complex DAGs |
| **Executor Type** | LocalExecutor (dev), CeleryExecutor (prod) | KubernetesExecutor | SequentialExecutor | Flexible; scale with Celery |
| **Scheduler Model** | Leader-based HA | Distributed | Single master | Simpler; sufficient throughput |
| **Log Storage** | S3 + MongoDB | Only S3 | Only PostgreSQL | S3 for archival, MongoDB for streaming |

---

## 11. Summary

This Distributed Job Scheduler handles 100,000+ scheduled jobs with 500,000 daily executions across 500+ worker nodes. The scheduler parses DAGs every 30 seconds, triggers jobs on schedule using cron expressions, and topologically sorts tasks for maximum parallelization. PostgreSQL stores immutable DAG definitions, job runs, and task state with strong consistency. Message queue (RabbitMQ/Celery) distributes tasks to workers with priority support. Workers stream logs to MongoDB/S3 for searchability and long-term archival. Task dependency resolution with topological sort enables diamond patterns and fan-in/fan-out parallelization. Exponential backoff retry logic with configurable SLA timeouts ensures fault tolerance (99.95% uptime). Worker autoscaling adjusts capacity based on queue depth and resource utilization. Failure handling includes leader election for scheduler HA, graceful worker drain, and idempotent task design for exactly-once semantics. Comprehensive monitoring tracks scheduling lag, task success rates, and worker utilization with Prometheus and Grafana visualization.

---

## 12. References

- Apache Airflow Documentation: https://airflow.apache.org/docs/
- Airflow Architecture: https://airflow.apache.org/docs/apache-airflow/stable/concepts/architecture.html
- Celery Distributed Task Queue: https://docs.celeryproject.org/
- Prefect Modern Workflow Orchestration: https://docs.prefect.io/
- Google Cloud Composer (Managed Airflow): https://cloud.google.com/composer
- Dag Scheduling Algorithms: https://en.wikipedia.org/wiki/Topological_sorting
- Distributed Task Scheduling: https://research.google/pubs/pubpage/?id=43438/
- Exactly-Once Semantics in Workflows: https://www.confluent.io/blog/exactly-once-semantics-are-possible-heres-how-apache-kafka-does-it/
