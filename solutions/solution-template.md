# System Design Solution Template

> Every problem solution will follow this structure. It mirrors the flow of a real 45–60 minute system design interview.

---

## [Problem Number]. [Problem Name]

**Difficulty:** Easy / Medium / Hard
**Category:** [e.g., Social Media, Messaging, Infrastructure]
**Real-World Examples:** [e.g., Twitter, X, Threads]

---

### 1. Requirements Clarification (5 min)

#### 1.1 Functional Requirements (FRs)
> What must the system do?

- FR1: ...
- FR2: ...
- FR3: ...

#### 1.2 Non-Functional Requirements (NFRs)
> Quality attributes the system must exhibit.

- NFR1: ...
- NFR2: ...
- NFR3: ...

#### 1.3 Out of Scope
> Explicitly state what you are NOT designing to show focus.

- ...
- ...

---

### 2. Back-of-the-Envelope Estimation (5 min)

#### 2.1 Scale
| Metric | Estimate |
|--------|----------|
| DAU (Daily Active Users) | |
| Read:Write ratio | |
| Requests per second (RPS) | |
| Peak RPS (assume 3–5× avg) | |

#### 2.2 Storage
| Data Type | Size per unit | Volume/day | Retention | Total |
|-----------|--------------|------------|-----------|-------|
| | | | | |

#### 2.3 Bandwidth
| Direction | Calculation | Result |
|-----------|------------|--------|
| Ingress | | |
| Egress | | |

#### 2.4 Memory (Cache)
| What to Cache | Size Estimate | Eviction Policy |
|---------------|--------------|-----------------|
| | | |

---

### 3. API Design (5 min)

> Define the core APIs exposed by the system. Use REST or gRPC style.

#### API 1: `[METHOD] /api/v1/resource`
```
Request:
{
  "field1": "type",
  "field2": "type"
}

Response:
{
  "status": "string",
  "data": { ... }
}
```

#### API 2: `[METHOD] /api/v1/resource/:id`
```
Request: ...
Response: ...
```

> Note: Include authentication (API key / JWT), rate limiting headers, and pagination where applicable.

---

### 4. Data Model / Schema Design (5 min)

#### 4.1 Database Choice Justification
| Use Case | DB Type | Specific Technology | Why |
|----------|---------|-------------------|-----|
| | | | |

#### 4.2 Core Entities & Schema

**Entity 1: `table_name`**
| Column | Type | Constraints | Notes |
|--------|------|------------|-------|
| | | | |

**Entity 2: `table_name`**
| Column | Type | Constraints | Notes |
|--------|------|------------|-------|
| | | | |

#### 4.3 Relationships
- Entity A → Entity B: [one-to-many / many-to-many / etc.]

---

### 5. High-Level Design (10 min)

> Describe the main components and how they interact. Include an ASCII diagram.

#### 5.1 Architecture Diagram

```
┌──────────┐     ┌──────────────┐     ┌──────────────┐
│  Client   │────▶│  API Gateway │────▶│   Service A  │
└──────────┘     └──────────────┘     └──────────────┘
                        │                     │
                        ▼                     ▼
                 ┌──────────────┐     ┌──────────────┐
                 │  Service B   │     │   Database    │
                 └──────────────┘     └──────────────┘
```

#### 5.2 Component Descriptions
| Component | Responsibility |
|-----------|---------------|
| | |

#### 5.3 Core Workflow

> Step-by-step description of the primary user flow, illustrated with a Mermaid sequence diagram.

```mermaid
sequenceDiagram
    participant C as Client
    participant AG as API Gateway
    participant S as Service
    participant DB as Database
    participant Cache as Cache

    C->>AG: 1. Send request
    AG->>S: 2. Route to service
    S->>Cache: 3. Check cache
    Cache-->>S: 4. Cache miss
    S->>DB: 5. Query database
    DB-->>S: 6. Return data
    S->>Cache: 7. Update cache
    S-->>AG: 8. Return response
    AG-->>C: 9. Send response
```

**Step-by-step:**

1. User does X...
2. API Gateway routes to...
3. Service processes...
4. Data is stored in...
5. Response returned...

---

### 6. Deep Dive into Key Components (15 min)

> This is where you demonstrate depth. Pick 2–3 of the most critical/interesting components and explain them in detail.

#### 6.1 [Component/Challenge 1 Name]

**Problem:** ...
**Solution:** ...
**How it works:**
- ...
- ...

**Trade-offs:**
| Option | Pros | Cons |
|--------|------|------|
| Option A | | |
| Option B | | |

**Decision:** [Which option and why]

#### 6.2 [Component/Challenge 2 Name]

**Problem:** ...
**Solution:** ...
**How it works:**
- ...

#### 6.3 [Component/Challenge 3 Name]

**Problem:** ...
**Solution:** ...

---

### 7. Scalability & Performance (5 min)

#### 7.1 Scaling Strategy
| Layer | Strategy | Details |
|-------|----------|---------|
| Application | Horizontal scaling | Stateless services behind load balancer |
| Database | Sharding / Read replicas | Shard key: ... |
| Cache | Distributed cache | Redis cluster with ... |
| CDN | Edge caching | Static assets + ... |

#### 7.2 Performance Optimizations
- ...
- ...

#### 7.3 Database Scaling
- **Read replicas:** ...
- **Sharding strategy:** ...
- **Shard key:** ... (and why)

---

### 8. Reliability & Fault Tolerance (5 min)

#### 8.1 Failure Scenarios & Mitigation
| What Can Fail | Impact | Mitigation |
|---------------|--------|-----------|
| | | |

#### 8.2 Data Durability
- Replication strategy: ...
- Backup strategy: ...

#### 8.3 Availability
- Target SLA: ...
- Redundancy approach: ...

---

### 9. Monitoring & Observability

#### 9.1 Key Metrics
| Metric | What It Tells You | Alert Threshold |
|--------|-------------------|----------------|
| | | |

#### 9.2 Logging & Tracing
- Structured logging for ...
- Distributed tracing with ...

---

### 10. Trade-offs & Alternatives Considered

> Summarize the key decisions made and alternatives rejected.

| Decision | Chosen | Alternative | Why |
|----------|--------|-------------|-----|
| | | | |

---

### 11. Summary

> 3–4 sentence recap of the design highlighting the most important architectural decisions and why they satisfy the requirements.

---

### References
- [Relevant engineering blog post 1]
- [Relevant engineering blog post 2]
- [Relevant paper or resource]

---

## Template Usage Notes

### Time Allocation for a 45-min Interview
| Section | Time | Priority |
|---------|------|----------|
| Requirements Clarification | 5 min | Must Do |
| Estimation | 3–5 min | Should Do |
| API Design | 3–5 min | Must Do |
| Data Model | 5 min | Must Do |
| High-Level Design | 10 min | Must Do |
| Deep Dive | 10–15 min | Must Do |
| Scalability | 5 min | Should Do |
| Reliability | 3–5 min | Should Do |
| Monitoring | 2 min | Nice to Have |
| Trade-offs | 2 min | Nice to Have |

### Tips for Using This Template
1. **Don't be rigid** — In a real interview, let the conversation flow. This template is a checklist, not a script.
2. **Lead with requirements** — Always clarify before designing. It shows maturity.
3. **Draw first, talk second** — Get a diagram on the whiteboard/screen early.
4. **Go broad, then deep** — Cover the full system first, then dive into 2–3 interesting areas.
5. **State trade-offs explicitly** — Interviewers care more about your reasoning than a "perfect" answer.
6. **Tie back to requirements** — Keep connecting your design choices to FRs and NFRs.
