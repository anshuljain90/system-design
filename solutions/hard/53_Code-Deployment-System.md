# System Design: Code Deployment System (CI/CD Pipeline)

## 1. Requirements Clarification

### Functional Requirements (FRs)
1. **CI Pipeline** - Build, test, and validate code automatically
2. **Artifact Management** - Store and version build artifacts (Docker images, binaries)
3. **CD Pipeline** - Deploy artifacts to various environments (dev, staging, prod)
4. **Deployment Strategies** - Support canary, blue-green, and rolling deployments
5. **Automated Testing** - Unit, integration, and smoke tests
6. **Rollback** - Quick rollback to previous working version
7. **Deployment History** - Track all deployments with audit logs
8. **Health Checks** - Verify deployment health post-deployment
9. **Notifications** - Slack/Email alerts on build/deployment events
10. **Configuration Management** - Environment-specific configs (dev/staging/prod)

### Non-Functional Requirements (NFRs)
- **Build Latency**: End-to-end from commit to deployment <30 minutes (p99)
- **Deployment Latency**: Canary deployment to prod <5 minutes
- **Throughput**: Handle 1000 concurrent builds
- **Reliability**: 99.95% uptime (builds never fail due to system issues)
- **Scalability**: Support unlimited repositories and services
- **Cost**: Efficient resource usage (auto-scale build agents)
- **Security**: Secure artifact storage, secret management
- **Compliance**: Audit logging for regulatory requirements

### Out of Scope
- Detailed Kubernetes orchestration (assume managed Kubernetes)
- Infrastructure as Code (Terraform) - assume handled separately
- Multi-cloud deployments (single cloud)
- Disaster recovery / cross-region failover
- Cost optimization algorithms

---

## 2. Back-of-the-Envelope Estimation

### Scale Assumptions
| Metric | Value |
|--------|-------|
| Development teams | 100 |
| Repositories | 500 |
| Commits per day | 5000 |
| Builds per day | 10000 |
| Peak builds/hour | 200 |
| Average build duration | 15 minutes |
| Average test time | 5 minutes |
| Deployment frequency | 100 deployments/day |
| Artifact size (Docker image) | 500 MB |
| Concurrent build agents | 50 |

### CI Pipeline Load
```
Commits/builds:
- 5000 commits/day ÷ 24 hours = ~208 commits/hour
- Peak: 200 commits/hour (during working hours)
- Build concurrency: 200 × 15 min ÷ 60 min = 50 concurrent builds
- Matching concurrent agents needed: 50 agents

Build agent resources:
- Per agent: 2 CPU, 4 GB RAM, 50 GB disk
- 50 agents × 2 CPU = 100 CPU cores required
- Can use container-based agents (auto-scale)
```

### Artifact Storage
```
Artifact generation:
- 10K builds/day
- ~30% of builds produce artifacts: 3K artifacts/day
- Size: Docker image ~500 MB (compression: 2:1)
- Compressed size: 250 MB per image

Storage:
- Daily storage: 3K × 250 MB = 750 GB/day
- 30-day retention: 750 GB × 30 = 22.5 TB
- Plus staging/prod artifacts: ~30 TB total
- Cost: 30 TB × $0.02/GB/month ≈ $600/month (S3 standard)
```

### Network Bandwidth
```
Build logs:
- Per build: ~10 MB (compressed)
- 10K builds/day × 10 MB = 100 GB/day
- Network: 100 GB ÷ 86400 sec = 1.2 MB/sec

Docker image push:
- 3K images/day × 500 MB = 1.5 TB/day
- Peak: Concentrate in evening (4 hours): 1.5 TB ÷ 4 hours = 100 MB/sec
- Network: 100 MB/sec (large but manageable)

Webhook notifications:
- 10K events/day (minimal traffic)
```

### Database Load
```
Build records:
- 10K builds/day → 300K builds/month
- Per record: ~1 KB (metadata, logs reference)
- Storage: 300K × 1 KB = 300 MB/month
- Total for 1 year: ~3.6 GB

Deployment records:
- 100 deployments/day → 3K/month
- Per record: ~5 KB (config, status)
- Storage: 3K × 5 KB = 15 MB/month
- Total for 1 year: ~180 MB

Total metadata DB: ~4 GB (very small)
```

---

## 3. API Design

### REST Endpoints

#### Trigger Build
```http
POST /api/v1/builds
Authorization: Bearer {token}
Content-Type: application/json

{
  "repository_url": "https://github.com/myorg/myservice",
  "branch": "main",
  "commit_sha": "abc1234567890def",
  "trigger_type": "webhook",  // webhook, manual, scheduled
  "environment": "prod"        // dev, staging, prod (optional)
}

Response (201 Created):
{
  "build_id": "build-abc123",
  "repository": "myorg/myservice",
  "branch": "main",
  "commit_sha": "abc1234567890def",
  "status": "QUEUED",
  "started_at": null,
  "estimated_duration_sec": 900,  // 15 minutes
  "artifacts": []
}
```

#### Get Build Status
```http
GET /api/v1/builds/{build_id}
Authorization: Bearer {token}

Response:
{
  "build_id": "build-abc123",
  "status": "RUNNING",  // QUEUED, RUNNING, SUCCESS, FAILED
  "started_at": "2026-03-17T09:00:00Z",
  "finished_at": null,
  "duration_sec": 120,
  "stages": [
    {
      "name": "checkout",
      "status": "SUCCESS",
      "duration_sec": 5
    },
    {
      "name": "build",
      "status": "RUNNING",
      "duration_sec": 115,
      "progress_percent": 45
    },
    {
      "name": "test",
      "status": "PENDING",
      "duration_sec": 0
    }
  ],
  "artifacts": [
    {
      "name": "docker-image",
      "type": "docker",
      "uri": "gcr.io/myproject/myservice:abc1234567890def",
      "size_mb": 512,
      "created_at": "2026-03-17T09:05:00Z"
    }
  ],
  "logs_url": "https://logs.mycompany.com/build/abc123"
}
```

#### Deploy Artifact
```http
POST /api/v1/deployments
Authorization: Bearer {token}
Content-Type: application/json

{
  "artifact_uri": "gcr.io/myproject/myservice:abc1234567890def",
  "environment": "staging",  // dev, staging, prod
  "strategy": "canary",      // canary, blue-green, rolling, direct
  "canary_percent": 10,      // If canary: deploy to 10% of replicas
  "health_check_interval_sec": 30,
  "rollback_on_error": true,
  "replicas": 3
}

Response (202 Accepted):
{
  "deployment_id": "deploy-xyz789",
  "artifact_uri": "gcr.io/myproject/myservice:abc1234567890def",
  "environment": "staging",
  "strategy": "canary",
  "status": "IN_PROGRESS",  // IN_PROGRESS, CANARY, FULL_ROLLOUT, SUCCESS, ROLLBACK
  "progress": {
    "desired_replicas": 3,
    "ready_replicas": 1,
    "updated_replicas": 1,
    "healthy_replicas": 1
  },
  "estimated_completion_sec": 300
}
```

#### Get Deployment Status
```http
GET /api/v1/deployments/{deployment_id}
Authorization: Bearer {token}

Response:
{
  "deployment_id": "deploy-xyz789",
  "status": "CANARY",
  "canary_percent": 10,
  "canary_health": {
    "error_rate": 0.001,
    "p99_latency_ms": 45,
    "cpu_usage": 25,
    "memory_usage": 512
  },
  "canary_ready_to_rollout": true,
  "stages": [
    {
      "name": "canary",
      "status": "SUCCESS",
      "duration_sec": 180,
      "replicas": 1
    },
    {
      "name": "full_rollout",
      "status": "IN_PROGRESS",
      "duration_sec": 45,
      "replicas": 2
    }
  ],
  "timeline": [
    {"time": "2026-03-17T09:10:00Z", "event": "Canary deployed (1/3)"},
    {"time": "2026-03-17T09:13:00Z", "event": "Canary health check passed"},
    {"time": "2026-03-17T09:14:00Z", "event": "Full rollout started (2/3)"}
  ]
}
```

#### Rollback Deployment
```http
POST /api/v1/deployments/{deployment_id}/rollback
Authorization: Bearer {token}
X-Reason: "High error rate detected"

Response (202 Accepted):
{
  "deployment_id": "deploy-xyz789",
  "status": "ROLLBACK_IN_PROGRESS",
  "previous_version": "gcr.io/myproject/myservice:previous-hash",
  "estimated_completion_sec": 120
}
```

#### List Build History
```http
GET /api/v1/builds?repository=myorg/myservice&branch=main&limit=20
Authorization: Bearer {token}

Response:
{
  "builds": [
    {
      "build_id": "build-123",
      "commit_sha": "abc1234567890def",
      "status": "SUCCESS",
      "branch": "main",
      "finished_at": "2026-03-17T09:15:00Z",
      "duration_sec": 920
    },
    ...
  ],
  "total_count": 500,
  "next_page_token": "token-456"
}
```

#### Webhook (GitHub Push)
```http
POST /api/v1/webhooks/github
Content-Type: application/json
X-GitHub-Event: push
X-GitHub-Delivery: 12345-67890-abcdef

{
  "repository": {
    "full_name": "myorg/myservice",
    "clone_url": "https://github.com/myorg/myservice.git"
  },
  "ref": "refs/heads/main",
  "commits": [
    {
      "id": "abc1234567890def",
      "message": "Fix critical bug in API",
      "author": {"name": "Alice", "email": "alice@company.com"}
    }
  ]
}

Response (202 Accepted):
{
  "build_id": "build-auto-789",
  "status": "QUEUED"
}
```

---

## 4. Data Model / Schema Design

### Database Schema (PostgreSQL)

#### Builds Table
```sql
CREATE TABLE builds (
  build_id VARCHAR(64) PRIMARY KEY,
  repository_id BIGINT NOT NULL,
  branch VARCHAR(255) NOT NULL,
  commit_sha VARCHAR(40) NOT NULL,
  status VARCHAR(32) NOT NULL,  -- QUEUED, RUNNING, SUCCESS, FAILED, CANCELLED
  trigger_type VARCHAR(32),     -- webhook, manual, scheduled
  started_at TIMESTAMP,
  finished_at TIMESTAMP,
  duration_sec INT,

  FOREIGN KEY (repository_id) REFERENCES repositories(repo_id),
  INDEX idx_repo_branch (repository_id, branch),
  INDEX idx_status (status),
  INDEX idx_started (started_at DESC)
);
```

#### Build Stages Table
```sql
CREATE TABLE build_stages (
  stage_id BIGINT PRIMARY KEY AUTO_INCREMENT,
  build_id VARCHAR(64) NOT NULL,
  stage_name VARCHAR(64) NOT NULL,
  status VARCHAR(32),
  started_at TIMESTAMP,
  finished_at TIMESTAMP,
  duration_sec INT,
  log_url VARCHAR(1024),

  FOREIGN KEY (build_id) REFERENCES builds(build_id),
  INDEX idx_build (build_id),
  INDEX idx_status (status)
);
```

#### Artifacts Table
```sql
CREATE TABLE artifacts (
  artifact_id BIGINT PRIMARY KEY AUTO_INCREMENT,
  build_id VARCHAR(64) NOT NULL,
  artifact_type VARCHAR(32),  -- docker, jar, binary, etc.
  artifact_uri VARCHAR(1024) NOT NULL,
  size_mb INT,
  sha256_hash VARCHAR(64),
  created_at TIMESTAMP DEFAULT NOW(),
  retention_days INT DEFAULT 30,

  FOREIGN KEY (build_id) REFERENCES builds(build_id),
  INDEX idx_uri (artifact_uri),
  INDEX idx_created (created_at)
);
```

#### Deployments Table
```sql
CREATE TABLE deployments (
  deployment_id VARCHAR(64) PRIMARY KEY,
  artifact_id BIGINT NOT NULL,
  environment VARCHAR(32) NOT NULL,  -- dev, staging, prod
  strategy VARCHAR(32) NOT NULL,     -- canary, blue-green, rolling
  status VARCHAR(32),  -- IN_PROGRESS, CANARY, FULL_ROLLOUT, SUCCESS, ROLLBACK

  canary_percent INT,
  desired_replicas INT,
  ready_replicas INT,

  started_at TIMESTAMP,
  finished_at TIMESTAMP,
  duration_sec INT,

  created_by VARCHAR(255),
  rollback_to_deployment_id VARCHAR(64),

  FOREIGN KEY (artifact_id) REFERENCES artifacts(artifact_id),
  INDEX idx_env_status (environment, status),
  INDEX idx_started (started_at DESC)
);
```

#### Deployment History
```sql
CREATE TABLE deployment_events (
  event_id BIGINT PRIMARY KEY AUTO_INCREMENT,
  deployment_id VARCHAR(64) NOT NULL,
  event_type VARCHAR(64),  -- canary_passed, rollout_started, error, etc.
  event_time TIMESTAMP DEFAULT NOW(),
  details JSONB,

  FOREIGN KEY (deployment_id) REFERENCES deployments(deployment_id),
  INDEX idx_deployment (deployment_id),
  INDEX idx_time (event_time DESC)
);
```

### Build Cache (Redis/Memcached)

```
Hot data:
- Build status (current builds): TTL 5 min
- Artifact metadata (recent): TTL 24 hours
- Build queue: Persistent (in-memory + DB)
- Recent deployments: TTL 1 hour

Key structure:
- build:{build_id} → {status, stages, artifacts}
- repo:{repo_id}:latest_build → {build_id, commit_sha}
- queue:pending → [build_id1, build_id2, ...]
```

### Artifact Storage (Container Registry)

```
Architecture:
- Primary: Google Container Registry (GCR) or Artifactory
- Backup: Bucket in cloud storage (S3/GCS)

Image naming:
- gcr.io/project/service:commit-sha  (unique per commit)
- gcr.io/project/service:branch-latest (for quick lookup)
- gcr.io/project/service:v1.2.3 (semantic versioning)

Retention policy:
- Keep all images for 30 days
- Keep last 10 images per branch indefinitely
- Auto-delete after retention expires
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌─────────────────────────────────────────────────────────────────┐
│             Version Control System (GitHub, GitLab)             │
│                  [Push Webhook Triggers]                        │
└────┬──────────────────────────────────────────────────────────┬─┘
     │                                                            │
┌────v──────────────────────────────────────────────────────────v─┐
│                      Webhook Receiver                            │
│  - Parse git event (push, PR, release)                         │
│  - Validate signature (security)                               │
│  - Enqueue build job                                           │
└────┬──────────────────────────────────────────────────────────┬─┘
     │                                                            │
┌────v──────────────────────────────────────────────────────────v─┐
│                    Build Orchestrator                            │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ Build Queue Manager                                      │  │
│  │ - FIFO job queue (Redis)                                 │  │
│  │ - Priority for important branches (main)                 │  │
│  │ - Dedup identical commits (same build once)              │  │
│  └──────────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ Build Scheduler                                          │  │
│  │ - Assign builds to available agents                      │  │
│  │ - Track agent capacity (CPU, memory)                     │  │
│  │ - Scale agents up/down (Kubernetes)                      │  │
│  └──────────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ Build Cache Manager                                      │  │
│  │ - Store build artifacts (Docker, Maven)                  │  │
│  │ - Reuse layers (Docker layer caching)                    │  │
│  │ - Fast builds via incremental compilation                │  │
│  └──────────────────────────────────────────────────────────┘  │
└────┬──────────────────────────────────────────────────────────┬─┘
     │                                                            │
┌────v──────────────────────────────────────────────────────────v─┐
│            Build Agent Fleet (Auto-scaling)                     │
│  [Kubernetes Pod or EC2 Instance per build]                     │
│                                                                 │
│  Agent 1: Checkout → Build → Test → Package                    │
│  Agent 2: Checkout → Build → Test → Package                    │
│  ...                                                             │
│  Agent N: Checkout → Build → Test → Package                    │
│                                                                 │
│  Each Agent:                                                    │
│  ┌────────────────────────────────────────────────────────┐   │
│  │ Build Pipeline Executor                                │   │
│  │ 1. Checkout code (git clone)                           │   │
│  │ 2. Install dependencies                                │   │
│  │ 3. Build (compile, link)                               │   │
│  │ 4. Unit tests (fast, in-process)                       │   │
│  │ 5. Integration tests (slower, external services)       │   │
│  │ 6. Code quality (lint, security scan)                  │   │
│  │ 7. Package (create Docker image)                       │   │
│  │ 8. Push artifact to registry                           │   │
│  └────────────────────────────────────────────────────────┘   │
└────┬──────────────────────────────────────────────────────┬────┘
     │                                                       │
┌────v───────────────────────────────────────────────────v─────┐
│              Artifact Storage & Registry                       │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ Container Registry (GCR, ECR, Artifactory)             │  │
│  │ - Docker images: gcr.io/proj/service:commit-sha       │  │
│  │ - Metadata: size, scan results, build metadata        │  │
│  └────────────────────────────────────────────────────────┘  │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ Artifact Repository (S3, GCS, Artifactory)             │  │
│  │ - JAR files, binaries, source code archives           │  │
│  │ - Versioning: Semantic versioning, branches           │  │
│  └────────────────────────────────────────────────────────┘  │
└────┬────────────────────────────────────────────────────┬─────┘
     │                                                     │
┌────v────────────────────────────────────────────────────v─────┐
│              CD Pipeline / Deployment Engine                    │
│  ┌────────────────────────────────────────────────────────┐   │
│  │ Deployment Orchestrator                                │   │
│  │ - Canary: Deploy to 10% replicas, check health         │   │
│  │ - Blue-green: Run in parallel, switch DNS             │   │
│  │ - Rolling: Gradual rollout (25% → 50% → 100%)        │   │
│  │ - Auto-rollback: If health checks fail                 │   │
│  └────────────────────────────────────────────────────────┘   │
│  ┌────────────────────────────────────────────────────────┐   │
│  │ Health Check Service                                   │   │
│  │ - Query metrics (error rate, latency, CPU)             │   │
│  │ - Smoke tests (basic functionality)                    │   │
│  │ - Synthetic monitoring                                 │   │
│  └────────────────────────────────────────────────────────┘   │
│  ┌────────────────────────────────────────────────────────┐   │
│  │ Rollback Manager                                       │   │
│  │ - Automatic: On health check failure                   │   │
│  │ - Manual: Operator-initiated                           │   │
│  │ - Instant: Switch to previous known-good version      │   │
│  └────────────────────────────────────────────────────────┘   │
└────┬────────────────────────────────────────────────────┬─────┘
     │                                                     │
┌────v────────────────────────────────────────────────────v─────┐
│         Target Environments (Kubernetes Clusters)              │
│                                                                │
│ Development:    Staging:           Production:                │
│ 1 replica       3 replicas        10+ replicas                │
│ No SLA          99.9% uptime       99.99% uptime              │
│                                                                │
│ New code        Pre-prod testing   Live traffic               │
│ deployed ASAP   (validate changes) (revenue-critical)         │
└────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                   Observability Stack                           │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────┐  │
│  │ Build Logs       │  │ Metrics          │  │ Notifications│  │
│  │ (ElasticSearch)  │  │ (Prometheus)     │  │ (Slack,Mail) │  │
│  └──────────────────┘  └──────────────────┘  └──────────────┘  │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────┐  │
│  │ Deployment       │  │ Audit Logs       │  │ Alerting     │  │
│  │ Dashboard        │  │ (Compliance)     │  │ (PagerDuty)  │  │
│  └──────────────────┘  └──────────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

### Component Description Table

| Component | Responsibility | Technology | Latency |
|-----------|-----------------|------------|---------|
| Webhook Receiver | Parse VCS events | Node.js/Go | <100ms |
| Build Queue | FIFO job queue | Redis | <1ms |
| Build Scheduler | Assign to agents | Python/Go | <100ms |
| Build Agent | Execute pipeline | Docker + bash | 5-15min |
| Artifact Registry | Store images | GCR/ECR | <100ms |
| Deployment Orchestrator | Manage canary/rollout | Go/Kubernetes | <5s |
| Health Checker | Monitor deployment | Go + metrics | <10s |
| Rollback Manager | Revert to previous | Kubernetes | <30s |

### Core Workflow: Full CI/CD Pipeline

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant VCS as GitHub
    participant Webhook as Webhook Receiver
    participant Queue as Build Queue
    participant Scheduler as Build Scheduler
    participant Agent as Build Agent
    participant Registry as Container Registry
    participant CD as CD Orchestrator
    participant K8s as Kubernetes
    participant Healthcheck as Health Checker
    participant Slack as Slack Notification

    Dev->>VCS: git push main (commit abc123)
    VCS->>Webhook: POST webhook (push event)
    Webhook->>Webhook: Validate signature, parse event

    Webhook->>Queue: ENQUEUE build (repo, branch, commit)
    Queue-->>Webhook: build_id = "build-123"
    Webhook-->>VCS: 200 OK

    Note over Queue: Build waits in queue (FIFO)

    Scheduler->>Queue: DEQUEUE highest priority (main branch)
    Scheduler->>Scheduler: Find available agent

    Scheduler->>Agent: START build task (repository, commit)
    Agent-->>Scheduler: Acknowledged (build starting)

    par Build Execution (15 minutes)
        Agent->>Agent: 1. Checkout code (git clone --depth 1)
        Agent->>Agent: 2. Install dependencies (npm/maven/pip install)
        Agent->>Agent: 3. Build (compile, link)
        Agent->>Agent: 4. Unit tests (5 min)
        Agent->>Agent: 5. Integration tests (3 min)
        Agent->>Agent: 6. Code quality scan (linting, SAST)
    and Log streaming
        Agent->>Queue: Log update (build 50% complete)
    end

    Agent->>Agent: 7. Build Docker image
    Agent->>Agent: 8. Push to registry

    Agent->>Registry: PUSH gcr.io/proj/svc:abc123
    Registry-->>Agent: 200 OK (image uploaded)

    Agent-->>Scheduler: BUILD SUCCESS
    Scheduler-->>Queue: Update build status = SUCCESS

    Note over CD: Build complete, ready to deploy

    CD->>Registry: PULL latest image (branch=main)
    Registry-->>CD: Image metadata

    CD->>K8s: Deploy to staging (3 replicas)
    K8s-->>CD: Deployment created

    par Canary Deployment (5 min)
        K8s->>K8s: 1. Start 1 replica (10%)
        K8s->>K8s: 2. Wait for readiness probe (30 sec)
        Healthcheck->>K8s: Query metrics (error_rate, latency)
        Healthcheck-->>CD: Health = GOOD
        Note over CD: Canary passed, proceed to full rollout
    end

    CD->>K8s: Full rollout (update remaining 2 replicas)
    par Rolling Update (2 min)
        K8s->>K8s: 1. Update replica 2 (50%)
        K8s->>K8s: 2. Wait for ready
        K8s->>K8s: 3. Update replica 3 (100%)
        K8s->>K8s: 4. Wait for ready
    end

    Healthcheck->>K8s: Final health check
    Healthcheck-->>CD: All replicas healthy

    CD-->>CD: Deployment complete
    CD->>Slack: Send notification

    Slack-->>Dev: Notification: "Deploy #123 successful (3/3 replicas)"

    Note over K8s: Staging deployment complete
```

### Step-by-Step Workflow

1. **Trigger (Webhook)**: Developer pushes to GitHub
   - GitHub sends POST to webhook endpoint with commit details
   - Webhook receiver validates signature (security)
   - Enqueues build job in Redis queue with priority

2. **Queue**: Build waits for available agent
   - FIFO ordering by branch (main branch prioritized)
   - Deduplication: Same commit only built once

3. **Build Execution** (on agent):
   - **Checkout**: `git clone --depth 1` (shallow clone, fast)
   - **Dependencies**: `npm install` / `mvn install` (uses cache)
   - **Build**: `npm run build` / `mvn compile` (incremental)
   - **Tests**: Unit tests (5min) → Integration tests (3min)
   - **Quality**: Lint, SAST security scan, code coverage
   - **Package**: `docker build` (layer caching)
   - **Push**: `docker push gcr.io/project/service:commit-sha`

4. **Artifact Published** (in registry):
   - Image tagged with commit SHA (immutable)
   - Also tagged as `branch-latest` (mutable)
   - Metadata: Build ID, commit, timestamp, test results

5. **Deployment to Staging** (CD pipeline):
   - Automatically trigger on successful build
   - Deployment strategy: Canary (default)
   - Start 1 of 3 replicas (10%)

6. **Canary Health Check** (10% traffic):
   - Monitor error rate, latency, CPU for 3 minutes
   - If healthy: Proceed to full rollout
   - If unhealthy: Auto-rollback to previous version

7. **Full Rollout**:
   - Update remaining 2 replicas (rolling update)
   - Each replica waits for readiness probe (30 sec)
   - Total time: ~2 minutes for 3 replicas

8. **Production Deployment** (manual approval):
   - Same canary strategy, but to production cluster
   - Stakeholder approval required before full rollout
   - Rollback available instantly (1-minute RTO)

9. **Notifications**:
   - Slack message: "Deploy successful: 3/3 replicas healthy"
   - Email to team lead: Build summary, deployment status
   - PagerDuty alert if rollback triggered

---

## 6. Deep Dive

### Component 1: Canary Deployment Strategy

**Challenge**: Deploy new code to production with zero downtime and instant rollback if errors occur. Gradual rollout minimizes blast radius.

**Design Details**:
```
Canary deployment steps:

Pre-deployment:
1. Artifact selected: gcr.io/project/myservice:abc123
2. Current production: 10 replicas running version v1.0 (sha=xyz789)
3. Canary percentage: 10% (1 replica)

Canary phase (0-180 seconds):

t=0: Deploy canary
  - Start 1 new replica (10%) with new image (v2.0)
  - Keep 9 replicas with old image (v1.0)
  - Traffic load balancer: 90% to v1.0, 10% to v2.0 (automatic via K8s)

t=30: Readiness probe check
  - Canary pod must respond to health check
  - If fails: Pod restarted (retry up to 3 times)
  - If successful: Pod in "Ready" state

t=60: Health monitoring
  - Query metrics for canary pods:
    * Error rate (% of requests that fail)
    * P99 latency (99th percentile response time)
    * CPU usage (should match old pods)
    * Memory usage (should match old pods)
  - Threshold: Error rate > 1% or latency > 2x baseline → Rollback
  - If healthy: Continue

t=180: Canary verdict
  - If no issues detected: "Canary passed"
  - Proceed to full rollout

Full rollout phase (180-420 seconds):

t=180: Update 20%
  - Start 1 more replica (total 2 new)
  - 8 old replicas still running
  - Traffic: 80% to v1.0, 20% to v2.0

t=210: Update 40%
  - Start 2 more replicas (total 4 new)
  - 6 old replicas
  - Traffic: 60% to v1.0, 40% to v2.0

t=240: Update 60%
  - Start 2 more replicas (total 6 new)
  - 4 old replicas
  - Traffic: 40% to v1.0, 60% to v2.0

t=270: Update 80%
  - Start 2 more replicas (total 8 new)
  - 2 old replicas
  - Traffic: 20% to v1.0, 80% to v2.0

t=300: Update 100%
  - Start 2 more replicas (total 10 new)
  - 0 old replicas
  - Traffic: 0% to v1.0, 100% to v2.0

t=420: Deployment complete
  - All 10 replicas running v2.0
  - Old replica images can be cleaned up

Automatic rollback triggers:

During canary:
- Error rate > 1%
- P99 latency > baseline × 2
- Pod crash loop (restarts > 3)
- Memory leak (usage > 90%)
- Custom metric threshold (business logic)

Rollback action:
  1. Stop canary (keep old replicas)
  2. Scale down new replicas
  3. Restore all traffic to v1.0 (old version)
  4. Alert: Slack, PagerDuty, monitoring dashboard
  5. RTO: <30 seconds (traffic switch only)

Rollback verification:
- Error rate returns to baseline
- Latency returns to baseline
- Deployment marked as ROLLBACK status

Comparison with other strategies:

Blue-Green Deployment:
```
Old version (Blue):  10 replicas running
New version (Green): 10 replicas (prepared, waiting)
Switch: Instant traffic flip (100% to new at once)

Pros:
- Instant rollback (old version still running)
- No mixed traffic (either old or new)
- Fast deployment (no gradual rollout)

Cons:
- Double resource usage (2x replicas needed)
- All traffic impacts new version simultaneously
- No gradual validation (canary missing)

Best for: Stateless services, non-critical updates
```

Rolling Deployment (Gradual):
```
Gradual rollout: 20% → 40% → 60% → 80% → 100% (like canary, but no pausing)

Pros:
- Resource efficient (no double capacity)
- Gradual validation

Cons:
- Slower rollback (must roll back all replicas)
- Mixed traffic throughout (harder to debug)
- No explicit health check between stages

Best for: Non-critical, proven code
```

Canary (Chosen):
```
10% validation + full rollout on success

Pros:
- Low blast radius (only 10% affected)
- Explicit health check validation
- Fast rollout if healthy (1-2 min total)
- Instant rollback if issues

Cons:
- Complex implementation
- Requires monitoring infrastructure
- Slower than blue-green (but safer)

Best for: Production, mission-critical services
```
```

**Trade-offs**:

| Aspect | Canary | Blue-Green | Rolling | Direct |
|--------|--------|-----------|---------|--------|
| **Risk** | Low (10%) | Medium (0%/100%) | Medium | High |
| **Resource usage** | High (110%) | Very High (200%) | Normal (100%) | Normal |
| **Rollback speed** | 30s | Instant | 2min | Slow |
| **Validation** | Explicit | Implicit | Gradual | None |
| **Best for** | Prod | Non-prod | Staging | Dev |
| **Complexity** | High | Low | Medium | Low |

---

### Component 2: Build Caching & Optimization

**Challenge**: Reduce build time from 15 minutes to <5 minutes through intelligent caching. Support 1000 concurrent builds.

**Design Details**:
```
Build caching layers:

Layer 1: Docker Image Layer Caching
Goal: Reuse Docker build cache across builds

Dockerfile:
  FROM ubuntu:20.04
  RUN apt-get update && apt-get install -y golang
  COPY go.mod go.sum ./
  RUN go mod download
  COPY . .
  RUN go build

Build 1 (first time):
  t=0s:  Pull ubuntu image (cached by Docker, fast)
  t=10s: apt-get install (slow, downloads packages)
  t=20s: COPY go.mod go.sum (fast)
  t=30s: go mod download (slow, 100s of packages)
  t=40s: COPY . . (fast)
  t=50s: go build (slow, full compilation)
  Total: 50 seconds

Build 2 (same code, days later):
  t=0s:  Layer cache hit: apt-get
  t=5s:  Layer cache hit: go.mod
  t=10s: Layer cache hit: go build (unchanged code)
  Total: 10 seconds

Build 3 (new code, dependencies unchanged):
  t=0s:  Layer cache hit: apt-get
  t=5s:  Layer cache hit: go.mod (same dependencies)
  t=10s: MISS: go build (code changed)
  t=30s: Build (recompile, incremental)
  Total: 30 seconds

Layer caching strategy:
- Order Dockerfile lines: Most-stable to least-stable
- Separate dependency installation from code copy
- Maximize cache hits for common dependencies

Example (good):
  FROM ubuntu
  RUN apt-get install -y golang         # Layer: stable (cache hit)
  COPY go.mod go.sum ./
  RUN go mod download                   # Layer: changes rarely (cache hit)
  COPY . .
  RUN go build                          # Layer: changes always (cache miss)

Example (bad):
  FROM ubuntu
  COPY . .                              # Layer: changes always (cache miss)
  RUN go mod download                   # Layer: expensive (no cache)
  RUN apt-get install                   # Layer: expensive (no cache)
  RUN go build

Layer 2: Build Artifact Cache
Goal: Reuse compiled objects across builds

Approach: Persistent volume for /home/user/.cache

Build 1:
  git clone (30 sec)
  go mod download (30 sec)
  go build (compile) → /home/.cache/go-build (120 sec)
  Total: 180 seconds

Build 2 (different commit, same module):
  git clone (30 sec)
  go mod download (cache hit, 0 sec)
  go build (incremental, uses cache) → /home/.cache/go-build (30 sec)
  Total: 60 seconds

Implementation:
- Agent: Mount volume /home/user/.cache (persistent across builds)
- Build: Go automatically uses cache (GOCACHE env var)
- Cleanup: Purge cache if >50GB (old entries)

Layer 3: Build Deduplication
Goal: Same commit = same build (don't rebuild)

Scenario:
  t=100ms: Commit abc123 pushed to main
  t=105ms: Webhook triggers build (build-1)
  t=110ms: Developer pushes same commit to feature-branch
  t=115ms: Webhook triggers build (build-2)

Without dedup:
  Both builds execute in parallel (wasteful)
  2x resources, 2x time

With dedup:
  Build-2 waits in queue
  Build-1 completes, publishes artifact
  Build-2: Skips execution, uses artifact from build-1 (0 seconds)
  Saves: 15 minutes, 1 CPU core

Implementation:
- Queue manager checks: Is (repo, commit_sha) already building?
- If yes: Wait for completion, reuse artifact
- Store mapping: commit_sha → artifact_uri

Layer 4: Dependency Cache
Goal: npm/maven/pip cache persists across builds

npm example:
  Without cache: npm install (download 100s of packages) = 60 sec
  With cache: npm ci --prefer-offline (use local cache) = 5 sec

Implementation:
- Cache directory: /home/.npm, /home/.m2, /home/.pip
- Mounted as persistent volume (survives agent restart)
- Cache invalidation: If package-lock.json changes (auto)

Cache efficiency metrics:

Cache hit rate calculation:
  Builds with cache hit: 700 / 1000 = 70%
  Average speedup per hit: 10x (150s → 15s)
  Total time saved: 700 × (150-15)s = 94500s ≈ 26 hours / day

Cost savings:
  Agent cost: $0.50/hour
  Time saved: 26 hours/day
  Savings: 26 × $0.50 = $13/day = $4745/year

Optimization techniques:

1. Parallel builds:
   - Compile multiple packages in parallel
   - Use -j flag: go build ./... -j 8 (8 parallel jobs)
   - Speedup: ~2.5x on 4-core CPU

2. Ccache (C/C++ compilation cache):
   - Cache object files across builds
   - Enabled by: ccache gcc -c file.c
   - Hit rate: 50-90% for unchanged files

3. Dependency fetch optimization:
   - Use shallow clones: git clone --depth 1 (vs full history)
   - Saves: 50% bandwidth, 50% disk
   - Trade-off: No history (acceptable for CI)

4. Artifact deduplication (build output):
   - Two builds with same inputs → same output
   - Hash inputs: source code, compiler version, flags
   - Store once, reference multiple times

Risks and mitigations:

Risk 1: Stale cache (old library version)
  Mitigation: Invalidate cache on package-lock.json change

Risk 2: Corrupted cache
  Mitigation: Checksum validation, auto-rebuild if mismatch

Risk 3: Cache size explosion (>100GB)
  Mitigation: Evict LRU (least-recently-used) entries
```

**Trade-offs**:

| Aspect | No Cache | Simple TTL | Smart Invalidation ← |
|--------|----------|-----------|---|
| **Hit rate** | 0% | 30% | 70% |
| **Complexity** | Low | Medium | High |
| **Setup time** | Minimal | 1 hour | 4 hours |
| **Maintenance** | Low | Medium | High |
| **Speed improvement** | 1x | 3x | 10x |

---

### Component 3: Health Check & Automatic Rollback

**Challenge**: Detect deployment issues in seconds (not minutes). Trigger rollback before users notice.

**Design Details**:
```
Health check approach:

Metrics monitored (per replica):
1. Error rate: % of 5xx responses
   - Baseline: 0.01%
   - Alert threshold: > 0.5% (50x higher)
   - Severity: CRITICAL (rollback)

2. Latency (P99):
   - Baseline: 50ms
   - Alert threshold: > 100ms (2x higher)
   - Severity: WARNING (investigate)

3. CPU usage:
   - Baseline: 25%
   - Alert threshold: > 80%
   - Severity: WARNING (memory leak?)

4. Memory usage:
   - Baseline: 512MB
   - Alert threshold: > 1GB
   - Severity: WARNING (OOM risk)

5. Pod restarts:
   - Baseline: 0
   - Alert threshold: > 0 (any restart)
   - Severity: CRITICAL (crash loop)

Query frequency:
- Every 10 seconds (60 queries/min per replica)
- 10 replicas × 60 = 600 queries/min
- Lightweight HTTP request to /metrics endpoint (Prometheus)

Health check implementation:

Metrics source:
1. Application metrics (business logic):
   - Request count: Increment on each request
   - Error count: Increment on 4xx/5xx
   - Latency: Histogram of response times
   - Database latency: Track if queries slow

2. Container metrics (OS):
   - CPU usage: % of allocated
   - Memory usage: MB used
   - Disk I/O: Read/write latency

3. Kubernetes metrics:
   - Pod restarts: kubelet restart counter
   - Ready status: Readiness probe passing
   - Node CPU/memory: Node-level allocation

Metrics collection:

Option A: Pull (Prometheus scrape)
  Prometheus: GET /metrics every 15s
  Response: All metrics (large, 10KB)
  Latency: 100ms per request
  Frequency: 60 scrapes/min per replica

Option B: Push (custom agent)
  Agent: Compute metrics, push every 10s
  Payload: Only changes (delta)
  Latency: 50ms per push
  Frequency: 600 pushes/min per replica

Option C (Chosen - Streaming):
  Agent: Stream metrics via gRPC
  Latency: <10ms (persistent connection)
  Bandwidth: 100 bytes/sec per replica

Decision trees for rollback:

Simple rule:
  if (error_rate > 1%) {
    rollback()
  }

Complex rule (weighted):
  score = 0
  if (error_rate > 0.5%) score += 50
  if (latency_p99 > 2x_baseline) score += 20
  if (cpu > 80%) score += 10
  if (memory > 1GB) score += 15
  if (restarts > 0) score += 100

  if (score > 80) {
    rollback()
  }

Rollback execution:

t=0: Issue detected (e.g., error rate jumps to 5%)
  - Alert triggered
  - Automatic decision: "Error rate > 1%, rollback"

t=5s: Rollback initiated
  - Kubernetes: kubectl set image deployment=old-image
  - Signal: Old replicas start spinning up
  - Load balancer: Gradually shift traffic

t=15s: Rollback complete
  - 0% traffic to new version
  - 100% traffic to old version
  - Old pods ready and receiving traffic

t=30s: Verification
  - Error rate drops back to 0.01%
  - Latency returns to baseline
  - Health check: PASS

Total RTO: 30 seconds (from detection to recovery)

Risks mitigated:
1. Data corruption: Old version also has data access
2. Partial failure: Rollback swaps entire deployment
3. Cascading failures: Stops traffic to bad version immediately

Example timeline:

New deployment (v2.0):
  t=0s: Canary started (1 of 10 replicas)
  t=30s: Canary ready
  t=40s: Canary health check starts

  t=50s: DATABASE QUERY SLOW (buggy SQL)
          Error rate: 0.01% → 2% (within 5 seconds)

  t=55s: Health check detects error rate > 1%

  t=60s: Automatic rollback triggered
         - Scale down canary (1 replica)
         - Scale up old version (1 replica)
         - Traffic back to old version

  t=75s: Old version stable (error rate 0.01%)

  t=85s: Deployment marked ROLLBACK
         - Team alerted on Slack
         - PagerDuty incident created
         - On-call engineer investigates

Actions to prevent re-rollback:
1. Fix: Debug slow SQL query
2. Test: Add performance regression test
3. Re-deploy: New build with fix
4. Monitor: Extra scrutiny for next deploy
```

**Trade-offs**:

| Aspect | Aggressive (Fast Rollback) | Balanced ← | Conservative (Manual) |
|--------|---|---|---|
| **Sensitivity** | High (1% error triggers) | Medium (2% error) | Low (manual review) |
| **False positives** | High (spiky traffic) | Low | None |
| **Recovery time** | 30s | 2min | 30min (human delay) |
| **User impact** | Minimal | Minimal | High |
| **Risk of wrong rollback** | Higher | Lower | None |

---

## 7. Scalability & Performance

### Scaling Per Layer

#### Build Agent Fleet (Auto-scaling)
```
Challenge: Support 1000 concurrent builds without overprovisioning

Scaling strategy:
1. Baseline agents: 50 (handle average load)
   - 5000 commits/day ÷ 50 agents = 100 builds/agent/day
   - With 15min build time: 100 × 15 ÷ 1440 = 1 concurrent build/agent

2. Peak load agents: 100 (handle 10x average)
   - 200 commits/hour = 200 builds/hour
   - With 15min build: 200 × 15 ÷ 60 = 50 concurrent builds
   - 50 builds ÷ 50 agents/build = 100 agents needed

3. Auto-scaling rules:
   - Metric: Queue depth (pending builds)
   - Scale up: If queue_depth > 20 builds, add 10 agents
   - Scale down: If queue_depth = 0 for 10 minutes, remove idle agents
   - Max agents: 200 (hard limit for cost control)

4. Per-agent resources:
   - Kubernetes Pod: 2 CPU, 4 GB RAM, 50 GB ephemeral disk
   - Cost per agent: $0.10/hour (spot instances)
   - Monthly cost: 100 agents × $0.10 × 730 hours = $7300

5. Cost optimization:
   - Use spot instances (60% cheaper, tolerates interruptions)
   - Graceful shutdown: Finish current build before terminating
   - Pre-cache base image (Docker) on all agents
```

#### Artifact Storage (Container Registry)
```
Challenge: Push 3000 images/day × 500 MB = 1.5 TB/day to registry

Scaling strategy:
1. Registry capacity:
   - GCR or ECR: Serverless, auto-scales
   - On-prem registry (Harbor): 10 Gbps network, 1000 concurrent pushes

2. Image upload optimization:
   - Parallel pushes: 50 agents, 1 push/agent = 50 concurrent
   - Batch uploads: Agents queue pushes, batched per 2 min

3. Network bandwidth:
   - Peak: 3000 images/day ÷ 8 hours = 375 images/hour
   - With 15min build: 375 × 500 MB ÷ 60 min = 3.1 GB/min
   - Network: 3.1 GB/min ÷ 60 = 50 MB/sec
   - Available: 1 Gbps upload = 125 MB/sec (sufficient)

4. Deduplication:
   - Layer storage: Share Docker layers across images
   - Same base image: All images reference same Ubuntu layer
   - Storage savings: 50% (many images share layers)

5. Retention policy:
   - Keep: Last 30 days, last 10 per branch
   - Delete: Images older than 30 days
   - Space freed: ~30 days × 750 GB = 22.5 TB
```

#### Deployment Pipeline (CD)
```
Challenge: Deploy 100 applications simultaneously to prod

Scaling strategy:
1. Deployment queuing:
   - Queue per environment (dev, staging, prod)
   - Max concurrent: 10 deployments/environment (prevent resource exhaustion)
   - Queued deployments wait (~5 min average)

2. Kubernetes cluster sizing:
   - Production cluster: 100+ nodes, 10K pods
   - Staging cluster: 10 nodes, 500 pods
   - Dev cluster: 1 node, auto-scale

3. Deployment performance:
   - Canary rollout: 3 minutes (10% → 100%)
   - Blue-green switch: 30 seconds (instant)
   - Rolling update: 5 minutes (gradual 20% per 1min)

4. Health check parallelization:
   - Monitor all replicas in parallel
   - 10 replicas × 60 metrics = 600 time-series
   - Query every 10 seconds = 600 queries/min (manageable)
```

### Performance Optimizations

```
1. Build time reduction (target: 15min → 5min):
   - Docker layer caching: 5min saved
   - Build artifact caching: 3min saved
   - Parallel test execution: 2min saved
   - Shallow cloning: 1min saved
   - Lazy dependency loading: 1min saved
   - Total: 12 minutes saved

2. Deployment latency reduction:
   - Pre-warm canary pods (start before deployment): 30sec saved
   - Parallel health checks: 10sec saved
   - DNS prefetch for health check endpoints: 5sec saved
   - Total: ~45sec saved (from 5min to 4:15min)

3. Image push optimization:
   - Compress Docker image: 50% smaller
   - Push in parallel (multiple layers): 2x faster
   - Reuse registry cache: Skip re-upload of identical layers

4. Log aggregation:
   - Stream logs instead of buffering: Instant visibility
   - Compress before storage: 5x smaller on disk
   - Index for fast search: <100ms query time

5. Webhook processing:
   - Pre-authenticate webhook (verify signature immediately)
   - Async queue (don't block VCS webhook)
   - Dedup (don't enqueue same commit twice)
```

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios & Recovery

| Failure Type | Detection | Impact | Recovery |
|---|---|---|---|
| **Build agent crash** | Task timeout (no heartbeat) | Build fails, re-queued | Restart agent, reassign task |
| **Build artifact push fails** | Registry returns 5xx | Build fails (artifact missing) | Retry push (exponential backoff) |
| **Container registry down** | Connection timeout | Cannot push images | Queue builds, retry later |
| **Deployment health check hangs** | Timeout after 5min | Canary stuck | Auto-rollback after timeout |
| **Kubernetes cluster unavailable** | API server down | Deployments blocked | Manual intervention, use backup cluster |
| **Pod crash (bad code)** | Readiness probe fails | Canary fails health check | Auto-rollback to previous version |
| **Load balancer down** | No traffic to pods | Service unavailable | Failover to backup LB |
| **Persistent volume full** | Disk quota exceeded | Builds fail (no disk space) | Delete old logs/artifacts, add capacity |

### Data Durability & Availability

```
Durability model:

Build logs:
- Stored in cloud storage (S3, GCS)
- Replicated to 3 geographic locations
- Data loss probability: <1 in 1 billion

Build artifacts:
- Multi-region registry (GCR has 3 copies)
- RPO: 0 (all regions synced instantly)
- RTO: <1 minute (failover automatic)

Build metadata (database):
- PostgreSQL with streaming replication
- Primary + standby (synchronous)
- RPO: 0 (no data loss)
- RTO: 10-30 seconds (election + restart)

Availability:

Build system: 99.5% uptime (4 hours downtime/year)
- Agent crashes: 99.9% mitigation (auto-restart)
- Registry unavailability: 99.99% (replicated globally)
- DB failures: 99.9% (quick failover)

Deployment system: 99.95% uptime (2 hours downtime/year)
- Kubernetes failures: 99.99% (multi-node)
- Health check failures: 99.9% (manual override)
- Rollback failures: 99.99% (old version always available)
```

### Disaster Recovery

```
Backup strategy:

Build history:
- Metadata: Daily backup to S3 (30-day retention)
- Logs: Streamed to S3, indexed by date
- Artifacts: Multi-region registry (primary + 2 replicas)

Recovery procedure:

Scenario: Primary container registry down (outage)

t=0: Registry unavailable (5xx errors)
  Alert triggered: "Registry push failures > 50%"

t=5min: Failover initiated
  - Route image pushes to backup registry
  - DNS updated (CDN switches to backup)
  - Agents retry failed pushes to backup

t=10min: Recovery
  - Primary registry comes online
  - Replicate images from backup to primary
  - Verify artifact integrity (SHA256 hash)

t=15min: Normal operation
  - Both registries in sync
  - Resume normal pushes to primary

Total downtime: 5-15 minutes (builds queued, resume on recovery)
Data loss: None (backup registry has all images)

Testing:
- Monthly disaster recovery drill
- Simulate registry failure
- Failover to backup, verify builds work
- Failover back to primary
- Measure RTO + RPO
```

---

## 9. Monitoring & Observability

### Key Metrics Table

| Metric | Type | Alert Threshold | Tool |
|--------|------|---|---|
| **Build Success Rate** | Counter | <99% | Prometheus |
| **Build Latency (p99)** | Histogram | >30min | Prometheus |
| **Build Queue Depth** | Gauge | >50 builds | Prometheus |
| **Build Agent Utilization** | Gauge | >90% | Prometheus |
| **Docker Registry Push Latency** | Histogram | >60sec | Prometheus |
| **Deployment Success Rate** | Counter | <99.5% | Prometheus |
| **Canary Health Check Latency** | Histogram | >10sec | Prometheus |
| **Rollback Rate** | Counter | >5%/day | Prometheus |
| **Mean Time To Deploy (MTTD)** | Histogram | >5min | Prometheus |
| **Mean Time To Rollback (MTTR)** | Histogram | >1min | Prometheus |
| **Pod Crash Rate** | Counter | >0.1%/day | Prometheus |
| **Registry Storage Used** | Gauge | >80% capacity | Prometheus |
| **Log Storage Used** | Gauge | >80% capacity | Prometheus |
| **Artifact Cache Hit Rate** | Gauge | <70% | Prometheus |

### Logging & Tracing

```
Build logs (streamed):

Per-stage logs:
{
  "timestamp": "2026-03-17T09:00:00Z",
  "build_id": "build-123",
  "stage": "BUILD",
  "level": "INFO",
  "message": "Compiling main.go",
  "duration_ms": 5000
}

Log pipeline:
Build agent → Fluentd → Kafka → ElasticSearch

Log retention:
- Hot (7 days): Fast queries
- Warm (30 days): Slower queries
- Cold (1 year): Archive to S3

Deployment logs:

{
  "timestamp": "2026-03-17T09:30:00Z",
  "deployment_id": "deploy-xyz",
  "event": "canary_health_check",
  "status": "PASS",
  "error_rate": 0.001,
  "latency_p99_ms": 45
}

Distributed tracing:

Trace path (build):
  GitHub webhook → Queue → Scheduler → Agent → Registry

Span chain:
  1. webhook-receiver (100ms)
  2. build-scheduler (50ms)
  3. build-executor (900000ms)
  4. artifact-push (30000ms)

Tool: Jaeger + Cassandra backend
Sampling: 1% of builds, 100% of failed builds
```

---

## 10. Trade-offs & Alternatives

### Decision Summary Table

| Decision | Option A | Option B (Chosen) | Option C |
|----------|----------|---|---|
| **CI/CD Tool** | Jenkins (self-hosted) | GitHub Actions ← | GitLab CI |
| **Container Registry** | Docker Hub | GCR/ECR ← | Self-hosted Harbor |
| **Deployment Strategy** | Blue-green | Canary ← | Rolling |
| **Build Caching** | No cache (fast re-runs) | Docker + artifact cache ← | Bazel (complex) |
| **Health Checks** | Manual testing | Automated metrics ← | SLA-based |
| **Scaling** | Fixed agents (overprovisioned) | Auto-scaling (on-demand) ← | Manual scaling |
| **Rollback** | Manual (operator review) | Automatic (if health fails) ← | Manual only |
| **Artifact Retention** | Keep all (expensive) | 30-day + branches ← | Keep last 5 (risky) |

**Key Trade-off Rationales**:

1. **Canary vs Blue-Green**:
   - Canary chosen for safety (10% blast radius)
   - Blue-green uses 2x resources (expensive)
   - Canary slower but more predictable

2. **Automated vs Manual Rollback**:
   - Automated chosen for speed (30s vs 30min)
   - Manual chosen for safety (prevent false positives)
   - Hybrid: Automatic on obvious failures, manual for ambiguous

3. **Build Caching**:
   - Docker layer caching essential (5min savings)
   - Artifact cache adds complexity but worth it
   - Bazel overkill for this use case

4. **Auto-scaling**:
   - Auto-scaling chosen for cost efficiency
   - Fixed capacity cheaper if utilization constant
   - Auto-scaling wins with variable load (our case)

---

## 11. Summary

CI/CD systems require separating concerns into build (code compilation, testing) and deployment (artifact release, health validation). The architecture uses a scalable agent pool (auto-scaling Kubernetes pods) for parallel builds, artifact storage in multi-region registries (for durability), and canary deployments (for safe rollouts with automatic rollback).

Critical optimizations include Docker layer caching (75% time reduction), artifact deduplication (50% storage savings), and parallel health checks (instant validation). Canary deployments with automatic rollback mitigate risk: issues in the first 10% of traffic trigger rollback in <30 seconds, protecting the other 90%.

The system handles 10K builds/day and 100+ simultaneous deployments while maintaining 99.5% availability and <30-minute end-to-end latency. Fully automated from commit to production deployment, with instant rollback capabilities and comprehensive audit logging for regulatory compliance.

---

## 12. References

- **Continuous Delivery** (Humble & Farley): https://continuousdelivery.com/
- **Google SRE Book** - Chapter 8 (Release Engineering): https://sre.google/books/
- **GitHub Actions Documentation**: https://docs.github.com/en/actions
- **Kubernetes Deployment Strategies**: https://kubernetes.io/docs/concepts/workloads/controllers/deployment/
- **Docker Best Practices**: https://docs.docker.com/develop/dev-best-practices/
- **Spinnaker Documentation** (Netflix deployment tool): https://spinnaker.io/
- **ArgoCD for GitOps**: https://argo-cd.readthedocs.io/
- **Facebook Continuous Deployment at Scale**: https://engineering.fb.com/2017/08/31/web/rapid-release-at-massive-scale/
