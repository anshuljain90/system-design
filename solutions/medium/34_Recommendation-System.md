# Recommendation System Design (Netflix-style)

## 1. Requirements Clarification

### Functional Requirements
- Personalized content recommendations for each user
- Real-time recommendation generation (< 500ms)
- Multiple recommendation types: collaborative filtering, content-based, hybrid
- Trending/popular items across regions
- "New releases" carousel
- Personalized feed/homepage
- Search result re-ranking
- Related content recommendations
- A/B testing framework for algorithm changes
- Explain recommendations (why suggested)
- Handle cold start (new users/items)
- Feedback loop (clicks, watches, ratings)

### Non-Functional Requirements
- 100M+ active users
- 1M+ unique content items (movies, shows, etc.)
- Serve 10M recommendation requests per second
- P50 latency: < 100ms
- P99 latency: < 500ms
- 99.99% uptime
- Real-time model updates (hourly/daily)
- Support 50+ languages and regions
- Personalization using user history (100M+ events/day)
- Explainability of recommendations

### Out of Scope
- Content ingestion/upload
- Payment processing
- User authentication
- Video streaming infrastructure
- Detailed ranking algorithm (focus on architecture)

---

## 2. Back-of-the-Envelope Estimation

### Scale Calculations
```
Active users: 100M
Daily active users (DAU): 50M
Sessions per day: 100M (users may have multiple)
Recommendation requests: 50M users × 2 recommendations/session = 100M/day
Average RPS: 100M / 86400 = 1157 RPS
Peak RPS: 10,000 RPS (peak hours)

Content items: 1M movies + shows
User interactions: 100M/day (watch, click, rate, skip)

Interactions over time:
- 1 year: 100M interactions/day × 365 = 36.5B interactions
- 5 years: 182.5B interactions total
```

### Storage Estimation
```
User profiles:
- 100M users × 5KB (preferences, history) = 500GB

User-item interaction matrix:
- 100M users × 1M items = 100T entries
- Sparse matrix (avg 500 interactions/user) = 50B non-zero
- Stored as triplet (user, item, rating): 3 × 8 bytes = 24B × 50B = 1.2PB
- Compressed (sparse encoding): ~10TB (50:1 compression)

Item metadata:
- 1M items × 100KB (genres, synopsis, cast, etc.) = 100GB

User embedding vectors:
- 100M users × 256-dim embeddings × 4 bytes = 100GB

Item embedding vectors:
- 1M items × 256-dim embeddings × 4 bytes = 1GB

Recommendation cache:
- Top 1M users × 50 recommendations × 100 bytes = 5GB
- Replicated 3x for availability: 15GB

Total: ~10-20TB for active data (very manageable)
```

### Bandwidth Estimation
```
Recommendation requests:
- 100M/day × 1KB response = 100GB/day = 1.15 Mbps

Engagement events:
- 100M events/day × 100 bytes = 10GB/day = 0.115 Mbps

Model serving:
- Per request: 1KB input (user features) + 10KB features = 11KB
- 100M requests/day × 11KB = 1.1TB/day = 12.7 Mbps

Total: ~15 Mbps average, 150 Mbps peak
```

### Cache Estimation
```
Hot recommendations cache:
- Top 10M users' recommendations: 10M × 50 items × 100 bytes = 50GB
- Cache hit rate: 70% (repeated recommendations for inactive users)

Session cache:
- 1M concurrent users × 2KB = 2GB

Embedding cache:
- Top 1M items' embeddings: 1M × 256 × 4 = 1GB
- User embeddings: 100M × 256 × 4 = 100GB (too large, compute on-demand)

Total cache: ~150GB (distributed Redis cluster)
```

---

## 3. API Design

### Get Recommendations
```
GET /api/v1/users/{userId}/recommendations
Query Parameters:
  - count: integer (number of recommendations, default 10)
  - type: enum (personalized, trending, new_releases, related)
  - genre: string (optional filter)
  - language: string (optional filter)
  - exclude_watched: boolean (exclude already watched, default true)
  - exclude_ids: array (specific IDs to exclude)
  - explanation: boolean (include explanation, default false)

Response 200:
{
  "userId": "user_123",
  "recommendations": [
    {
      "itemId": "item_456",
      "title": "Breaking Bad",
      "imageUrl": "https://cdn.example.com/breaking-bad.jpg",
      "genre": ["drama", "crime"],
      "synopsis": "A high school chemistry teacher...",
      "rating": 4.8,
      "releaseDate": "2008-01-20",
      "duration": 47,
      "score": 0.92,
      "confidence": 0.85,
      "explanation": {
        "reason": "Similar to shows you watched",
        "factors": [
          "You watched Better Call Saul (similar creators)",
          "Drama and crime genres match your preferences",
          "High user rating (4.8/5)"
        ]
      },
      "metadata": {
        "watchedByFriends": 3,
        "trendsIn": ["US", "UK"],
        "newRelease": false
      }
    },
    {
      "itemId": "item_789",
      "title": "The Crown",
      "score": 0.88,
      "explanation": {
        "reason": "Trending in your region",
        "factors": [
          "Watched by 50K users in your region today",
          "4.7 rating from similar viewers"
        ]
      }
    }
  ],
  "requestId": "req_abc123",
  "generatedAt": "2026-03-17T10:30:00Z"
}
```

### Log User Interaction
```
POST /api/v1/users/{userId}/interactions

{
  "itemId": "item_456",
  "interactionType": "watch",  // watch, click, rating, skip
  "duration": 2700,  // seconds watched (for videos)
  "rating": 5,  // 1-5 stars if rating
  "context": {
    "source": "recommendation",  // where user found item
    "recommendationId": "rec_xyz",
    "surface": "homepage",
    "timestamp": "2026-03-17T10:31:00Z"
  }
}

Response 202:
{
  "eventId": "evt_001",
  "status": "received",
  "timestamp": "2026-03-17T10:31:00Z"
}
```

### Search and Re-rank
```
GET /api/v1/search?q=action&sort=relevance&rerank=true

Response 200:
{
  "query": "action",
  "results": [
    {
      "itemId": "item_123",
      "title": "Mad Max Fury Road",
      "originalScore": 0.95,  // Search relevance
      "personalizedScore": 0.98,  // After reranking
      "rank": 1
    },
    {
      "itemId": "item_456",
      "title": "John Wick",
      "originalScore": 0.92,
      "personalizedScore": 0.88,  // Lower than original (already watched)
      "rank": 2
    }
  ],
  "totalResults": 5000
}
```

### Get Item Details with Recommendations
```
GET /api/v1/items/{itemId}?includeRelated=true

Response 200:
{
  "itemId": "item_456",
  "title": "Breaking Bad",
  "rating": 4.8,
  "relatedItems": [
    {
      "itemId": "item_789",
      "title": "Better Call Saul",
      "reason": "Same creator",
      "score": 0.94
    },
    {
      "itemId": "item_101",
      "title": "The Wire",
      "reason": "Similar genre and themes",
      "score": 0.89
    }
  ]
}
```

---

## 4. Data Model / Schema Design

### Database Choice
**Primary: PostgreSQL** for user/item metadata, interactions
**Embeddings: Elasticsearch/Milvus** for vector similarity search
**User-Item Matrix: Cassandra or Spark RDD** for collaborative filtering
**Cache: Redis** for hot recommendations and sessions
**Analytics: Spark + HDFS** for model training

### Tables

#### users
```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  external_id VARCHAR(255) UNIQUE,
  email VARCHAR(255),
  created_at TIMESTAMP,
  last_active TIMESTAMP,
  region VARCHAR(10),
  language VARCHAR(10),
  subscription_tier VARCHAR(50),
  preferences JSON,  -- Genre preferences, etc
  INDEX(region, language)
);
```

#### items
```sql
CREATE TABLE items (
  id SERIAL PRIMARY KEY,
  external_id VARCHAR(255) UNIQUE,
  title VARCHAR(500),
  synopsis TEXT,
  release_date DATE,
  genres ARRAY<VARCHAR(50)>,
  cast ARRAY<VARCHAR(255)>,
  director VARCHAR(255),
  rating FLOAT,
  duration INT,  -- minutes
  content_type VARCHAR(50),  -- movie, show, etc
  language VARCHAR(10),
  available_regions ARRAY<VARCHAR(10)>,
  embedding VECTOR(256),  -- For similarity
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  INDEX(genres, language),
  INDEX(release_date),
  INDEX(rating)
);
```

#### user_interactions
```sql
CREATE TABLE user_interactions (
  id BIGSERIAL PRIMARY KEY,
  user_id INT NOT NULL REFERENCES users(id),
  item_id INT NOT NULL REFERENCES items(id),
  interaction_type VARCHAR(50),  -- watch, click, rating, skip
  interaction_value FLOAT,  -- 1-5 for rating, 0-1 for engagement
  duration INT,  -- seconds watched
  context JSON,  -- source, surface, timestamp
  timestamp TIMESTAMP NOT NULL,
  UNIQUE(user_id, item_id, interaction_type, timestamp),
  INDEX(user_id, timestamp),
  INDEX(item_id, timestamp),
  INDEX(timestamp)
);
```

#### user_embeddings (Cache)
```
Column family: User embeddings
- Key: user_id
- Value: 256-dimensional vector (float32)
- Updated: Every 24 hours or on significant behavior change
- Computed from: User interaction history + demographic factors
```

#### recommendations_cache (Redis)
```
Key: user_id:recommendation_type:timestamp
Value:
{
  "recommendations": [
    {
      "itemId": 456,
      "score": 0.92,
      "explanation": "..."
    }
  ],
  "expiresAt": "2026-03-17T11:30:00Z"
}
TTL: 60 minutes (or until user updates)
```

#### user_sessions
```sql
CREATE TABLE user_sessions (
  id SERIAL PRIMARY KEY,
  user_id INT NOT NULL REFERENCES users(id),
  session_id VARCHAR(255) UNIQUE,
  device_type VARCHAR(50),  -- web, mobile, tv
  region VARCHAR(10),
  created_at TIMESTAMP,
  last_activity TIMESTAMP,
  INDEX(user_id, created_at)
);
```

#### recommendation_feedback (A/B Testing)
```sql
CREATE TABLE recommendation_feedback (
  id BIGSERIAL PRIMARY KEY,
  recommendation_id VARCHAR(255),
  user_id INT,
  item_id INT,
  algorithm_version VARCHAR(50),
  rank_position INT,
  was_clicked BOOLEAN,
  was_watched BOOLEAN,
  watch_duration INT,
  timestamp TIMESTAMP,
  INDEX(algorithm_version, timestamp),
  INDEX(user_id, recommendation_id)
);
```

---

## 5. High-Level Design

### Architecture Diagram
```
                    ┌──────────────────────┐
                    │   User/Client        │
                    │   (Web/Mobile/TV)    │
                    └──────────┬───────────┘
                               │
                    ┌──────────▼───────────┐
                    │  API Gateway         │
                    │  (Load Balanced)     │
                    └──────────┬───────────┘
                               │
        ┌──────────────────────┼──────────────────────┐
        │                      │                      │
   ┌────▼──────┐      ┌────────▼────────┐      ┌────▼──────┐
   │Recommendation    │ Search Service   │      │Interaction│
   │Service           │ (Re-ranking)     │      │Logger     │
   │                  │                  │      │           │
   └────┬──────┘      └────────┬────────┘      └────┬──────┘
        │                      │                    │
   ┌────▼──────┐      ┌────────▼────────┐      ┌────▼──────┐
   │Cache      │      │Elasticsearch/   │      │Message    │
   │(Redis)    │      │Vector DB        │      │Queue      │
   │           │      │(Embeddings)     │      │(Kafka)    │
   └───┬───────┘      └────────┬────────┘      └────┬──────┘
       │                       │                    │
   ┌───▼────────────────┬──────▼────────┐      ┌────▼──────┐
   │                    │               │      │Feature    │
   │ PostgreSQL         │ Cassandra or  │      │Store      │
   │ (Metadata)         │ Spark RDD     │      │(Compute)  │
   │                    │ (User-item)   │      │           │
   └────────────────────┴────────┬──────┘      └────┬──────┘
                                 │                  │
                        ┌────────▼──────┬───────────▼────┐
                        │                                │
                   ┌────▼─────┐              ┌──────────▼─┐
                   │ Model    │              │ Feature    │
                   │ Training │              │ Pipeline   │
                   │ (Spark)  │              │ (Spark)    │
                   └──────────┘              └────────────┘
                        │
                   ┌────▼──────────┐
                   │ Model Store   │
                   │ (S3/Artifact) │
                   └────────────────┘

   ┌────────────────────────────────────────┐
   │ Monitoring, Logging, Tracing           │
   │ Prometheus, ELK, Jaeger                │
   └────────────────────────────────────────┘
```

### Component Table

| Component | Purpose | Technology | Scale |
|-----------|---------|-----------|-------|
| API Gateway | Route requests | NGINX/Envoy | 10K RPS |
| Recommendation Service | Generate recommendations | Go/Python (TensorFlow Serving) | 10K RPS, <500ms |
| Search Service | Re-rank search results | Go | 5K RPS |
| Interaction Logger | Track user behavior | Python (async) | 100M events/day |
| Cache Layer | Hot recommendations | Redis cluster | 150GB |
| Vector DB | Embeddings lookup | Elasticsearch/Milvus | Similarity search |
| PostgreSQL | Metadata storage | PostgreSQL | User/item data |
| Cassandra | User-item matrix | Cassandra | Sparse matrix |
| Model Training | Train algorithms | Spark + TensorFlow | Offline, daily |
| Feature Store | Feature lookup | Spark/Feast | Real-time features |
| Message Queue | Async processing | Kafka | Event stream |

### Core Workflow with Sequence Diagram

**Workflow: User requests recommendations, system generates and returns**

```mermaid
sequenceDiagram
    participant User
    participant API as API Gateway
    participant RecSvc as Recommendation Service
    participant Cache as Redis Cache
    participant FeatureStore as Feature Store
    participant VectorDB as Vector DB (Embeddings)
    participant Model as Model Inference
    participant DB as PostgreSQL
    participant Kafka as Kafka (Events)

    User->>API: GET /recommendations (userId, count=10)
    API->>RecSvc: Route to recommender
    RecSvc->>Cache: Check cache (userId:personalized)
    Cache-->>RecSvc: Cache miss

    RecSvc->>FeatureStore: Get user features
    FeatureStore->>DB: Query user history (recent 100 items)
    DB-->>FeatureStore: Interactions
    FeatureStore->>FeatureStore: Compute engagement score
    FeatureStore-->>RecSvc: User features (age, region, preferences)

    RecSvc->>VectorDB: Get user embedding (cached)
    VectorDB-->>RecSvc: User vector (256-dim)

    RecSvc->>Model: Inference (user_features, user_embedding)
    Model->>VectorDB: Fetch top item candidates (1000)
    VectorDB->>VectorDB: Find nearest neighbors (cosine similarity)
    VectorDB-->>Model: Top 1000 similar items

    Model->>Model: Score candidates (using trained model)
    Model->>DB: Get metadata for top 50 (title, rating, genre)
    DB-->>Model: Item metadata
    Model->>Model: Apply business rules (freshness, diversity)
    Model-->>RecSvc: Top 10 recommendations with scores

    RecSvc->>RecSvc: Add explanations
    RecSvc->>Cache: Cache results (60 min TTL)
    RecSvc-->>API: Recommendations response
    API-->>User: Display recommendations

    User->>API: Click on recommended item
    API->>Kafka: Log interaction event
    Kafka-->>Kafka: Enqueue (userId, itemId, click, timestamp)
    Kafka->>FeatureStore: Update user features
    FeatureStore-->>Kafka: Processed
```

### Step-by-Step Workflow

1. **Request Reception**
   - User requests recommendations (personalized, trending, etc.)
   - API Gateway receives request with user ID, filters, count
   - Request routed to Recommendation Service

2. **Cache Lookup**
   - Check Redis cache for user's recommendations
   - Cache key: user_id:recommendation_type:region
   - Hit rate: 60-70% (many users have standard recommendations)
   - If cache hit: Return immediately (~20ms)

3. **Feature Retrieval**
   - If cache miss: Query Feature Store for user features
   - Features include: demographic, behavioral, temporal
   - Historical interactions: Last 100 items watched
   - Engagement scores computed (weighted by recency)
   - User embedding retrieved or computed on-the-fly

4. **Candidate Generation**
   - Retrieve user embedding (256-dimensional vector)
   - Query Vector DB for nearest neighbor items
   - Similarity: Cosine distance between user and item embeddings
   - Retrieve top 1000 candidate items (~100ms)

5. **Ranking**
   - Pass top 1000 candidates through ML model
   - Model combines multiple signals:
     - Collaborative filtering score (user-item similarity)
     - Content-based score (genre/theme matching)
     - Popularity score (trending, new releases)
     - Freshness boost (recency)
   - Apply business rules (diversity, exclusions)
   - Output: Top 10-50 items with scores (~50ms)

6. **Post-processing**
   - Filter already-watched items (if user prefers)
   - Apply regional availability
   - Generate explanations (why recommended)
   - Format response with metadata
   - Cache results (60-minute TTL)

7. **Response & Logging**
   - Return recommendations as JSON
   - Log recommendation event (for feedback)
   - Track: algorithm version, scores, user response

8. **Feedback Loop**
   - User clicks/watches recommended item
   - Log interaction to Kafka event stream
   - Feature Store updates user engagement
   - Model retraining pipeline picks up events
   - Next iteration: Recommendations improve

---

## 6. Deep Dive

### 6.1 Collaborative Filtering at Scale

**Challenge**: Compute user-item similarity for 100M users × 1M items matrix (sparse, 100T entries).

| Approach | Pros | Cons | Trade-off |
|----------|------|------|----------|
| **Dense matrix factorization** | Captures latent factors | O(nmk) complexity, memory limits | Baseline |
| **SVD/NMF** | Mathematically sound | Recompute expensive, doesn't scale | Offline only |
| **Approximate nearest neighbor** | Fast, scalable | Approximate (not exact) | Our choice (ANN) |
| **Streaming collaborative filtering** | Real-time updates | Complex algorithm | Advanced |

**Chosen: Matrix factorization with ANN for scalability**

```
Collaborative Filtering via Matrix Factorization:
R ≈ U × V^T

Where:
- R: User-item rating matrix (100M × 1M)
- U: User factor matrix (100M × k) where k=256 latent factors
- V: Item factor matrix (1M × 256)

Example:
User 123 factors: [0.5, 0.2, 0.8, ..., 0.3] (256 dims)
Item 456 factors: [0.4, 0.3, 0.7, ..., 0.2] (256 dims)

Prediction:
rating(user_123, item_456) = dot_product(U[123], V[456])
                            = 0.5*0.4 + 0.2*0.3 + ... ≈ 0.92

Training (offline):
- Use SGD or alternating least squares (ALS)
- Process 100M interactions/day
- Update model daily (compute new embeddings)
- Takes ~2 hours on Spark cluster
```

**Approximate Nearest Neighbor (ANN) for scaling**:
```
Problem: For each user, find K most similar items
Brute force: 100M × 1M = 100T comparisons (too slow)

Solution: Use HNSW (Hierarchical Navigable Small World)
- Approximate nearest neighbor search
- O(log n) search complexity
- Index: 1M items with 256-dim vectors
- Index size: ~10GB
- Query time: <100ms for top 1000 items

Approximate matching:
user_embedding = [0.5, 0.2, 0.8, ..., 0.3]

Find K-nearest items in embedding space:
HNSW.search(user_embedding, K=1000)
→ Top 1000 items by cosine similarity
→ Returned in ~50-100ms
```

**Sparsity optimization**:
```
100M users × 1M items = 100T entries
Average interactions per user: 500
Total non-zero entries: 50B

Sparse storage:
- Store only non-zero entries as triplets: (user_id, item_id, rating)
- 50B × 24 bytes = 1.2PB (raw)
- Compressed (sparse matrix format): ~10TB

Sampling for training:
- Don't train on all 50B interactions
- Sample: 1% = 500M interactions
- Weekly retraining: Sufficient for model updates
```

---

### 6.2 Cold Start Problem (New Users/Items)

**Challenge**: Recommend to new users with no history; recommend new items with no ratings.

| Approach | Pros | Cons | Trade-off |
|----------|------|------|----------|
| **Content-based filtering** | Works without history | Ignores collaborative signals | For new users |
| **Popularity-based** | Simple, reliable | Generic recommendations | Fallback |
| **Demographic features** | Scalable onboarding | Less accurate than personalized | For new users |
| **Hybrid (bandits)** | Balance exploration/exploitation | Complex | Production |
| **Contextual information** | Use device, time, location | Privacy concerns | Optional |

**Chosen: Hybrid approach with exploration**

```python
# Cold start strategy for new user (no history)

def recommend_cold_start_user(user_id, user_features):
    user_age = user_features['age']
    user_region = user_features['region']
    user_language = user_features['language']

    # Strategy 1: Content-based matching
    # Match user demographics to popular items in their cohort
    similar_users = find_similar_users_by_demographics(
        age=user_age,
        region=user_region,
        language=user_language,
        min_similarity=0.8
    )
    # Get items popular with similar users
    content_based_items = get_items_popular_with_users(similar_users)

    # Strategy 2: Popularity in region
    # Items trending in user's region
    popular_items = get_trending_items(region=user_region)

    # Strategy 3: Exploration (recommendation diversity)
    # Recommend a mix of item genres
    # Helps learn user preferences faster
    exploratory_items = get_diverse_items_by_genre()

    # Combine all strategies
    recommendations = combine_recommendations(
        content_based_items,
        popular_items,
        exploratory_items,
        weights=[0.4, 0.4, 0.2]  # Adjust based on A/B testing
    )

    return recommendations

# Cold start strategy for new item (no ratings)
def recommend_new_item(item_id, item_features):
    item_title = item_features['title']
    item_genres = item_features['genres']
    item_cast = item_features['cast']
    item_director = item_features['director']

    # Strategy 1: Content-based matching
    # Find users who liked similar items
    similar_items = find_similar_items_by_content(
        genres=item_genres,
        cast=item_cast,
        director=item_director
    )
    users_who_liked = get_users_who_watched(similar_items)

    # Strategy 2: Genre affinity
    # Users who like this genre
    genre_affinity_users = get_users_by_genre_affinity(item_genres)

    # Target: Mix of similar item likers + genre enthusiasts
    target_users = combine_user_sets(users_who_liked, genre_affinity_users)

    return target_users
```

**Bootstrapping with exploration**:
```
First 10 recommendations to new user:
- 30% popular items (reduce risk)
- 40% demographic-matched items (targeted)
- 20% exploratory (diverse genres, learn preferences)
- 10% trending (leverage social proof)

After user watches/rates 5+ items:
- Compute user embedding (latent factors)
- Switch to collaborative filtering
- Reduce exploratory component
```

---

### 6.3 Real-time Model Updates & A/B Testing

**Challenge**: Improve recommendations without breaking existing user experience.

| Approach | Pros | Cons | Trade-off |
|----------|------|------|----------|
| **Batch retraining daily** | Simple, stable | 24h delay in learning | Baseline |
| **Online learning** | Real-time adaptation | Complex, potential instability | Advanced |
| **Bandit algorithms** | Exploration/exploitation | Requires careful tuning | Contextual |
| **A/B testing** | Measure real impact | Slower iteration | Our choice |

**Chosen: Daily batch training + A/B testing framework**

```python
# Daily training pipeline
def retrain_model_daily():
    # Collect events from past 24 hours
    interactions = spark.read.kafka(
        "kafka://interactions",
        start_time="24h_ago",
        end_time="now"
    )

    # Feature engineering
    features = compute_features(interactions)

    # Negative sampling (implicit feedback)
    positive_pairs = extract_positive_pairs(features)
    negative_samples = sample_negative_pairs(features)

    # Model training
    model = train_collaborative_filtering(
        positive_pairs=positive_pairs,
        negative_samples=negative_samples,
        embedding_dim=256,
        learning_rate=0.01,
        epochs=5
    )

    # Model evaluation
    metrics = evaluate_model(model, validation_data)
    print(f"Metrics: {metrics}")

    # If metrics better than current: Deploy
    if metrics['recall@100'] > baseline['recall@100']:
        model.save_to_artifact_store(model_version="v123")
        return model
    else:
        return current_model

# A/B testing framework
def setup_ab_test(new_model_version, control_model_version):
    experiment = {
        "name": "new_cf_model_v123",
        "start_time": "2026-03-17T00:00:00Z",
        "duration": "7 days",
        "allocation": {
            "control": 50,  # 50% users get old model
            "treatment": 50  # 50% users get new model
        },
        "metrics": {
            "primary": ["click_through_rate", "watch_time"],
            "secondary": ["session_length", "daily_active_return"]
        }
    }

    # Randomize users into buckets
    for user in users:
        bucket = hash(user.id) % 100
        if bucket < 50:
            user.assigned_model = control_model_version
        else:
            user.assigned_model = treatment_model_version

    # Run experiment for 7 days
    # Collect metrics for both groups
    # Statistical analysis (t-test)

    results = analyze_experiment(experiment)
    if results['p_value'] < 0.05 and results['treatment_uplift'] > 0:
        # New model is better: Roll out to 100%
        rollout_model(treatment_model_version, percentage=100)
    else:
        # No statistical significance
        # Keep control model
        pass
```

**Canary deployment**:
```
Phase 1: Canary (1% traffic)
- Deploy new model to 1% of users
- Monitor metrics for 24 hours
- Check for errors, crashes, anomalies

Phase 2: Gradual rollout
- If healthy: 10% → 25% → 50% → 100%
- Each phase: 24h monitoring
- Fast rollback if issues detected

Phase 3: Full rollout
- 100% of traffic on new model
- Monitor metrics for 1 week
- Success!
```

---

## 7. Scalability & Performance

### Horizontal Scaling Strategy

**Recommendation Service**
```
Current: 10 service instances
- 1K RPS per instance
- Total capacity: 10K RPS

Scaling:
- Stateless services (can add/remove)
- Load balanced by API Gateway
- Cache reuses across instances
- Scale to 100 instances for 100K RPS peak
```

**Vector DB (Embeddings)**
```
Current: Elasticsearch cluster (10 nodes)
- ~1M items with 256-dim vectors
- Vectorized search: <100ms per query

Scaling:
- Shard by item ID (e.g., 100 shards)
- 1M items / 100 shards = 10K items per shard
- Replicate each shard 3x
- Total nodes: 300 (10 shards × 3 replicas × 10 data centers)
```

**Cache Layer**
```
Current: Redis cluster (10 nodes, 150GB)
- Cache hit rate: 70%
- Reduces load on recommendation service

Scaling:
- Add Redis nodes as cache grows
- Consistent hashing for distribution
- TTL management (hourly purge)
```

### Performance Optimizations

**Caching Strategy**
```
L1: Local in-memory cache (recommendation service)
- Top 1M users' recommendations
- Hit rate: 50%
- TTL: 10 minutes

L2: Distributed cache (Redis)
- Top 100M users' recommendations
- Hit rate: 20%
- TTL: 60 minutes

L3: Database (PostgreSQL)
- Full data for cache misses
- Hit rate: Remaining 30%

Combined: (50% + 20% + 30%) = 100% availability
```

**Feature Caching**
```
User features:
- Cache for 1 hour
- Pre-fetch features for top 1M users daily
- Lazy load for tail users

Item metadata:
- Cache indefinitely (changes rarely)
- Invalidate on updates
```

**Model Serving Optimization**
```
- Use TensorFlow Lite for faster inference
- Batch requests: 100 users per inference call
- GPU acceleration (NVIDIA)
- Quantization: Reduce model size 4x
- Latency: 50ms per batch = 0.5ms per user
```

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios

| Scenario | Impact | Detection | Recovery |
|----------|--------|-----------|----------|
| **Service down** | No recommendations | Health check fail | Auto-restart (10s) |
| **Cache miss spike** | Increased latency | P99 > 500ms | Fall back to DB |
| **Model inference slow** | User sees delay | Timeout >1s | Use cached recommendations |
| **Vector DB down** | Can't compute similarity | Query timeout | Use popularity ranking |
| **PostgreSQL down** | Can't fetch metadata | Connection fail | Use cached data |
| **Bad model deploy** | Poor recommendations | Click-through rate drops | Quick rollback (1h) |
| **Cascade failure** | System overload | CPU spike, queue buildup | Circuit breaker + rate limit |

### Data Durability

**Model Artifacts**
- Stored in S3 (replicated 3x)
- Version history: Keep last 10 models
- Point-in-time recovery: Can rollback to any version
- RTO: <1 hour (rollback time)

**User Interactions**
- Stored in Kafka (3 replication factor)
- HDFS backup: Daily snapshots
- ACID compliance: Transactions

**Cache Data**
- Non-critical: Loss acceptable
- Rebuilds automatically (recompute)
- No durability requirements

### Availability

**Target: 99.99% (52 minutes downtime/year)**

```
Component reliability:
- API Gateway: 99.95%
- Recommendation Service: 99.95%
- Cache: 99.9%
- PostgreSQL: 99.99%
- Elasticsearch: 99.95%

Combined: 99.90% (with fallbacks)
Improved via:
- Graceful degradation (popular recs if slow)
- Circuit breakers (prevent cascades)
- Failover (replicas)
```

---

## 9. Monitoring & Observability

### Key Metrics

| Metric | Target | Alert | Tool |
|--------|--------|-------|------|
| **Recommendation p50 latency** | 100ms | >200ms | Prometheus |
| **Recommendation p99 latency** | 500ms | >1000ms | Prometheus |
| **Cache hit rate** | 70% | <60% | Redis metrics |
| **Click-through rate** | Baseline | -10% vs baseline | Custom |
| **Watch completion rate** | Baseline | -5% vs baseline | Custom |
| **Model freshness** | <24h old | >48h | Monitoring |
| **Error rate** | <0.1% | >0.5% | Prometheus |
| **Feature store latency** | <100ms | >300ms | Prometheus |
| **Model inference latency** | <50ms | >100ms | Prometheus |

### Logging & Tracing

**Recommendation request log**:
```json
{
  "timestamp": "2026-03-17T10:30:00Z",
  "request_id": "req_abc123",
  "user_id": "user_456",
  "algorithm_version": "cf_v123",
  "recommendations": [
    {
      "item_id": "item_789",
      "rank": 1,
      "score": 0.92,
      "source": "collaborative_filtering"
    }
  ],
  "latency_ms": 87,
  "cache_hit": false,
  "features_used": ["watch_history", "engagement_score"]
}
```

**Distributed tracing**:
```
Recommendation request trace:
  total: 87ms
  ├─ Feature retrieval: 20ms
  ├─ Vector DB query: 35ms
  ├─ Model inference: 25ms
  ├─ Post-processing: 5ms
  └─ Serialization: 2ms
```

---

## 10. Trade-offs & Alternatives

| Decision | Choice | Rationale | Alternative |
|----------|--------|-----------|-------------|
| **Offline vs online learning** | Offline (daily) | Simple, stable | Online (complex) |
| **Collaborative vs content-based** | Hybrid | Captures both signals | One or other (limited) |
| **Vector DB** | Elasticsearch | Familiar, good performance | Milvus (faster), FAISS (offline) |
| **Cache layer** | Redis | Fast, widely used | Memcached (simpler), local (less distributed) |
| **Model type** | Matrix factorization | Proven, scalable | Deep learning (slower inference) |
| **A/B testing duration** | 7 days | Balance significance + speed | 30 days (slower) |
| **Recommendation count** | 10 default | Good balance UX | 5 (too few), 50 (too many) |
| **Personalization depth** | 256-dim embeddings | Balance quality + speed | 512-dim (slower), 64-dim (less accurate) |

---

## 11. Summary

The Netflix-style Recommendation System processes 100M requests daily for 100M users across 1M content items using a hybrid approach combining collaborative filtering (matrix factorization with 256-dimensional embeddings) and content-based filtering. The architecture uses a distributed Vector DB (Elasticsearch) for fast similarity search (K-NN in <100ms), PostgreSQL for metadata, and Redis for caching recommendations (70% hit rate). Feature Store computes user engagement in real-time, and an ML model scores top 1000 candidates before returning top 10 recommendations with explanations. The system handles cold start via demographic matching and exploration, and continuously improves via daily batch retraining with A/B testing framework. Horizontal scaling to 100K RPS is achieved through stateless services, distributed caching, and GPU-accelerated model serving.

---

## 12. References

- Collaborative Filtering Tutorial: https://surprise.readthedocs.io/
- Matrix Factorization for Recommendations: https://arxiv.org/abs/1708.05024
- ANN Search (HNSW): https://arxiv.org/abs/1603.09320
- Netflix Prize: https://en.wikipedia.org/wiki/Netflix_Prize
- YouTube Recommendation System: https://research.google/pubs/the-youtube-video-recommendation-system/
- LinkedIn Recommendation System: https://engineering.linkedin.com/feed
- Designing Machine Learning Systems by Chip Huyen
- Elasticsearch documentation: https://www.elastic.co/guide/en/elasticsearch/reference/current/
- TensorFlow Serving: https://www.tensorflow.org/tfx/guide/serving
- Apache Spark MLlib: https://spark.apache.org/mllib/
- Feast Feature Store: https://feast.dev/
