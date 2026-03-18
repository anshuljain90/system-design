# System Design: Google Maps (Navigation, Routing, ETA)

## 1. Requirements Clarification

### Functional Requirements
- Search for locations (addresses, POIs, business names)
- Display maps with real-time traffic data
- Route planning with multiple transport modes (driving, transit, walking, cycling)
- Turn-by-turn navigation with real-time recalculation
- ETA and time prediction for routes
- Real-time traffic overlay (color-coded road congestion)
- POI information (restaurants, gas stations, hotels with ratings)
- Offline map support (download regions)
- Street View and 3D maps
- Alternative routes with comparison
- Traffic incidents (accidents, road closures)

### Non-Functional Requirements
- **Scale**: 2B+ users, 500M+ daily active users, 10M+ queries/min peak
- **Latency**: Route calculation <1s, ETA <500ms, search <500ms
- **Coverage**: 200+ countries, 100M+ roads mapped
- **Accuracy**: ETA accuracy within 15% (goal), routing 99.99% correct
- **Updates**: Traffic data every 5 minutes, map updates (roads) monthly
- **Scalability**: Support seasonal peaks (holidays, events)

### Out of Scope
- Real-time parking availability
- Advanced incident detection (beyond reported incidents)
- Custom routing rules (delivery constraints)
- Weather integration

---

## 2. Back-of-the-Envelope Estimation

### Scale
- **Daily Active Users**: 500M
- **Queries Per Minute**: 10M (peak)
- **RPS (Queries Per Second)**: 10M / 60 = ~167K RPS
- **Route Requests**: 20% of queries = 33K RPS
- **ETA Requests**: 30% of queries = 50K RPS
- **Search Requests**: 40% of queries = 67K RPS
- **Location Updates** (traffic data): 500K sensors reporting every 5 min = ~100K updates/sec

### Storage
- **Road Graph**: 100M roads × 500 bytes = 50 GB compressed (key/value store)
- **Map Tiles** (all zoom levels, all regions):
  - 10K × 10K tiles per zoom level (0-20)
  - ~1M tiles per zoom level × 20 levels = 20M tiles
  - ~100 KB per tile average = 2 PB for all tiles
  - Cached in CDN (~100 TB hot)
- **Traffic Data**: Real-time speed for 100M road segments
  - 100M × 4 bytes (speed) × 2 snapshots = 800 MB
- **ETA Model**: Historical trip data for ML
  - 500M daily trips × 7 days × 2 KB = 7 TB
- **POI Database**: 500M+ places
  - 500M × 500 bytes (name, ratings, address) = 250 GB

### Bandwidth
- **Map Tiles**: 500M users × 50 map tiles/user/session × 100 KB = 2.5 PB/day (CDN handles)
- **Traffic Data**: 100K updates/sec × 1 KB = 100 Mbps
- **Search Results**: 67K RPS × 5 KB = 335 Mbps
- **Route + ETA**: 83K RPS × 10 KB = 830 Mbps

---

## 3. API Design

### Search API

**Autocomplete Search** (Real-time):
```
GET /maps/api/place/autocomplete/json?input=coffee&location=40.7128,-74.0060&radius=5000

Response:
{
  "predictions": [
    {
      "description": "Coffee Shop, 123 Main St, New York, NY",
      "place_id": "place:uuid1",
      "structured_formatting": {
        "main_text": "Coffee Shop",
        "secondary_text": "123 Main St, New York, NY"
      },
      "distance_meters": 250
    },
    ...
  ],
  "status": "OK"
}
```

**Place Details**:
```
GET /maps/api/place/details/json?place_id=place:uuid1&fields=name,rating,photos,opening_hours,address

Response:
{
  "result": {
    "place_id": "place:uuid1",
    "name": "Coffee Shop",
    "rating": 4.5,
    "rating_count": 1200,
    "formatted_address": "123 Main St, New York, NY 10001",
    "opening_hours": {
      "open_now": true,
      "weekday_text": ["Monday: 6AM-9PM", ...]
    },
    "photos": [
      {"height": 1200, "width": 800, "url": "..."}
    ],
    "geometry": {
      "location": {"lat": 40.7128, "lng": -74.0060},
      "viewport": {...}
    }
  },
  "status": "OK"
}
```

### Routing API

**Get Directions**:
```
GET /maps/api/directions/json
  ?origin=40.7128,-74.0060
  &destination=40.7580,-73.9855
  &waypoints=40.7200,-73.9900
  &alternatives=true
  &mode=driving

Response:
{
  "routes": [
    {
      "summary": "Broadway to Central Park",
      "legs": [
        {
          "start_location": {"lat": 40.7128, "lng": -74.0060},
          "end_location": {"lat": 40.7200, "lng": -73.9900},
          "distance": {"text": "2.5 km", "value": 2500},
          "duration": {"text": "12 mins", "value": 720},
          "duration_in_traffic": {"text": "18 mins", "value": 1080},
          "steps": [
            {
              "html_instructions": "Head northeast on Broadway",
              "distance": {"value": 500},
              "duration": {"value": 45},
              "start_location": {"lat": 40.7128, "lng": -74.0060},
              "end_location": {"lat": 40.7160, "lng": -73.9940},
              "polyline": {"points": "..."}  # Encoded polyline
            },
            ...
          ]
        }
      ],
      "polyline": {
        "points": "..."  # Encoded polyline for entire route
      },
      "bounds": {
        "northeast": {"lat": 40.7580, "lng": -73.9855},
        "southwest": {"lat": 40.7128, "lng": -74.0060}
      }
    }
  ],
  "status": "OK"
}
```

**Get ETA** (Real-time):
```
POST /maps/api/routes/eta
Request:
{
  "origin": {"latitude": 40.7128, "longitude": -74.0060},
  "destination": {"latitude": 40.7580, "longitude": -73.9855},
  "travel_mode": "driving",
  "departure_time": "2024-03-15T10:30:00Z",  # Optional, defaults to now
  "traffic_model": "best_guess"  # "best_guess", "pessimistic", "optimistic"
}

Response:
{
  "routes": [
    {
      "distance_meters": 2500,
      "duration_seconds": 720,
      "duration_in_traffic_seconds": 1080,
      "eta": "2024-03-15T10:48:00Z",
      "eta_with_traffic": "2024-03-15T10:48:00Z",
      "confidence": 0.85,  # ETA confidence (0-1)
      "polyline": "..."
    }
  ],
  "traffic_aware": true
}
```

### Traffic API

**Get Real-Time Traffic**:
```
GET /maps/api/traffic/speedlayer
  ?region=us&coverage=best

Response:
[
  {
    "segment_id": "seg:uuid1",
    "road_name": "Broadway",
    "start_location": {"lat": 40.7128, "lng": -74.0060},
    "end_location": {"lat": 40.7160, "lng": -73.9940},
    "speed_kmh": 15,
    "speed_limit_kmh": 50,
    "congestion_level": "heavy",  # "light", "moderate", "heavy", "stopped"
    "timestamp": "2024-03-15T10:30:00Z"
  },
  ...
]
```

---

## 4. Data Model / Schema Design

### Database Choice
- **Road Graph**: **Custom Graph DB** (RocksDB, Cassandra for key-value) or **Neo4j**
- **Map Tiles**: **S3/GCS** (object storage) with CDN caching
- **Traffic Data**: **Redis** (real-time updates) + **Time-series DB** (InfluxDB for history)
- **POI Database**: **Elasticsearch** (full-text search) + **PostgreSQL** (metadata)
- **Routing Index**: **Custom spatial index** (precomputed shortest-paths, contraction hierarchies)

### Entity Schemas

**Road Segment (Graph DB - RocksDB)**
```
Key: segment:{segment_id}
Value: {
  "segment_id": "seg:uuid",
  "start_node_id": "node:123",
  "end_node_id": "node:456",
  "road_name": "Broadway",
  "road_type": "primary_road",  # "primary", "secondary", "tertiary", "residential"
  "length_meters": 500,
  "speed_limit_kmh": 50,
  "is_oneway": false,
  "lanes": 2,
  "surface": "asphalt",
  "restrictions": [
    {"type": "no_left_turn", "hours": "peak"}
  ],
  "forward_node_id": "node:456",
  "backward_node_id": "node:123",
  "geometry": "LINESTRING(...)",  # WKT format
  "tags": {"building": "yes", "tunnel": "yes"},
  "last_updated": "2024-02-15T00:00:00Z"
}
```

**Road Node (Graph DB)**
```
Key: node:{node_id}
Value: {
  "node_id": "node:123",
  "latitude": 40.7128,
  "longitude": -74.0060,
  "edges": [
    {"segment_id": "seg:uuid1", "target_node": "node:456"},
    {"segment_id": "seg:uuid2", "target_node": "node:789"}
  ],
  "is_intersection": true
}
```

**Traffic Speed (Redis + Time-Series)**
```
Redis (Real-time):
Key: traffic:speed:{segment_id}:{timestamp_minute}
Value: {
  "segment_id": "seg:uuid",
  "speed_kmh": 15,
  "speed_limit_kmh": 50,
  "congestion_level": "heavy",
  "confidence": 0.92,
  "timestamp": "2024-03-15T10:30:00Z",
  "vehicle_count": 450
}

Retention: 2 hours in Redis (rolling window)

InfluxDB (Historical):
Time-series points:
  measurement: traffic_speed
  tags: {segment_id, road_name, congestion_level}
  fields: {speed_kmh, confidence}
  timestamp: 2024-03-15T10:30:00Z

Retention: 30 days
```

**POI (Elasticsearch + PostgreSQL)**
```
Elasticsearch Index (for search):
{
  "place_id": "place:uuid",
  "name": "Coffee Shop",
  "category": "restaurant",
  "subcategory": "cafe",
  "description": "Best coffee in town",
  "location": {
    "lat": 40.7128,
    "lon": -74.0060
  },
  "address": "123 Main St, New York, NY",
  "rating": 4.5,
  "review_count": 1200,
  "opening_hours": "6AM-9PM",
  "phone": "+1 212 XXX XXXX",
  "website": "https://...",
  "photos": ["photo_url_1", "photo_url_2"],
  "tags": ["wifi", "outdoor_seating", "vegetarian_options"]
}

PostgreSQL (Metadata):
CREATE TABLE places (
  place_id UUID PRIMARY KEY,
  name VARCHAR(255),
  category VARCHAR(100),
  latitude FLOAT,
  longitude FLOAT,
  address VARCHAR(500),
  rating FLOAT,
  review_count INT,
  owner_id VARCHAR(50),
  verified BOOLEAN,
  created_at TIMESTAMP,
  updated_at TIMESTAMP
);

CREATE INDEX idx_places_rating ON places(rating DESC);
CREATE INDEX idx_places_category ON places(category);
```

**Routing Cache (Pre-computed Shortest Paths)**
```
Contraction Hierarchies: For fast shortest-path queries

Preprocessing (offline):
  1. Run Dijkstra from each important node (junctions, landmarks)
  2. Precompute shortest paths to all other important nodes
  3. Store in key-value: path:{start}:{end} → distance, polyline

Query-time (online):
  1. Map origin/destination to nearby important nodes
  2. Lookup pre-computed path
  3. Connect actual origin/destination to nearest important node
  4. Compose final route from cached segments

Result: O(1) lookup instead of O(V log V) Dijkstra

Trade-off:
  ✓ Fast (milliseconds)
  ✗ Only works for important routes (can't handle all combinations)
  Solution: Hybrid - precompute frequent, compute on-demand for rare routes
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌──────────────────────────────────────────────────────────┐
│                    User Applications                      │
│  ┌─────────────┐  ┌──────────────┐  ┌────────────────┐   │
│  │Web (JS)     │  │iOS App       │  │Android App     │   │
│  │(Maps JS)    │  │(Swift)       │  │(Kotlin/Java)   │   │
│  └─────────────┘  └──────────────┘  └────────────────┘   │
└──────────────────┬───────────────────────────────────────┘
                   │ (HTTPS REST / gRPC)
        ┌──────────┼──────────┬───────────────┐
        │          │          │               │
    ┌───▼──┐  ┌────▼───┐ ┌───▼──┐  ┌────────▼────┐
    │Search│  │Routing │ │Traffic│  │Tile Service │
    │API   │  │API     │ │API    │  │(Maps)       │
    │67K   │  │50K     │ │100K   │  │             │
    │RPS   │  │RPS     │ │RPS    │  │             │
    └───┬──┘  └────┬───┘ └───┬──┘  └────────┬────┘
        │          │         │              │
    ┌───▼──────────▼─────────▼──────────────▼────────┐
    │              Microservices Layer                │
    │                                                 │
    │  ┌──────────────────┐  ┌─────────────────┐    │
    │  │Search Service    │  │Routing Service  │    │
    │  │(Elasticsearch)   │  │(Dijkstra/CH)   │    │
    │  └──────────────────┘  └─────────────────┘    │
    │                                                 │
    │  ┌──────────────────┐  ┌─────────────────┐    │
    │  │Traffic Service   │  │ETA Service (ML) │    │
    │  │(Speed aggregator)│  │(XGBoost model)  │    │
    │  └──────────────────┘  └─────────────────┘    │
    │                                                 │
    │  ┌──────────────────┐  ┌─────────────────┐    │
    │  │Tile Renderer     │  │POI Service      │    │
    │  │(Vect. tiles)     │  │(Redis cache)    │    │
    │  └──────────────────┘  └─────────────────┘    │
    │                                                 │
    └────────────┬──────────────────────┬────────────┘
                 │                      │
    ┌────────────▼─────────────────────▼────────┐
    │        Data & Index Layer                  │
    │                                            │
    │  ┌────────────────┐  ┌──────────────┐    │
    │  │RocksDB         │  │PostgreSQL    │    │
    │  │(Road Graph)    │  │(POI metadata)│    │
    │  │50 GB compressed│  │              │    │
    │  └────────────────┘  └──────────────┘    │
    │                                            │
    │  ┌────────────────┐  ┌──────────────┐    │
    │  │Redis           │  │Elasticsearch │    │
    │  │(Traffic speeds)│  │(POI search)  │    │
    │  │(Route cache)   │  │              │    │
    │  └────────────────┘  └──────────────┘    │
    │                                            │
    │  ┌────────────────┐  ┌──────────────┐    │
    │  │InfluxDB        │  │S3/GCS        │    │
    │  │(Traffic hist.) │  │(Map tiles)   │    │
    │  │                │  │(2 PB)        │    │
    │  └────────────────┘  └──────────────┘    │
    │                                            │
    └────────────────────────────────────────────┘
         │                │              │
    ┌────▼──────┐ ┌───────▼────┐  ┌─────▼──────┐
    │CDN         │ │Kafka/Pub-  │  │Spark Batch │
    │(Map Tiles) │ │Sub (Events)│  │(Analytics) │
    │100 TB      │ │            │  │            │
    └────────────┘ └────────────┘  └────────────┘
```

### Component Table

| Component | Technology | Role | Scale |
|-----------|------------|------|-------|
| **Search** | Elasticsearch + PostgreSQL | Place search with geo-filtering | 67K RPS per region |
| **Routing** | Contraction Hierarchies (CH) | Shortest path, <100ms | 50K RPS |
| **ETA** | XGBoost ML model + historical data | Estimate arrival time | 50K RPS |
| **Traffic** | Real-time speed aggregator | Ingest + serve traffic speed | 100K RPS |
| **Road Graph** | RocksDB key-value store | Compressed graph (50 GB) | <1ms lookup |
| **Map Tiles** | Protocol Buffers vector tiles | Render map on client | CDN cached |
| **POI Service** | Elasticsearch index | Fast full-text POI search | <500ms |
| **Caching** | Redis | Cache popular routes, traffic | In-memory fast lookup |
| **Analytics** | InfluxDB + Spark | Historical traffic patterns | Batch processing |

### Core Workflow

#### User Searches for Coffee → Sees Results on Map → Gets Directions with ETA

```mermaid
sequenceDiagram
    participant User as User<br/>(App)
    participant SearchAPI as Search<br/>API
    participant SearchSvc as Elasticsearch<br/>Search Service
    participant POI_Cache as Redis<br/>POI Cache
    participant RouteAPI as Routing<br/>API
    participant RouteSvc as Routing<br/>Service (CH)
    participant TrafficAPI as Traffic<br/>API
    participant TrafficCache as Redis<br/>Traffic Cache
    participant ETA_Service as ETA<br/>Service (ML)

    User->>SearchAPI: GET autocomplete?input=coffee
    SearchAPI->>POI_Cache: GET popular_searches:coffee
    POI_Cache-->>SearchAPI: Cache HIT (recent searches)
    SearchAPI-->>User: 10 results (instant, from cache)

    User->>SearchAPI: GET place_details?place_id=place:123
    SearchAPI->>SearchSvc: Query Elasticsearch
    SearchSvc->>SearchSvc: Filter by radius + rating
    SearchSvc-->>SearchAPI: Full POI details (name, rating, photos)
    SearchAPI-->>User: Display POI on map

    User->>RouteAPI: GET directions<br/>(origin, destination=place:123)
    RouteAPI->>RouteSvc: Calculate shortest path
    RouteSvc->>RouteSvc: Load road graph from RocksDB
    RouteSvc->>RouteSvc: Run Contraction Hierarchy
    RouteSvc-->>RouteAPI: Polyline + distance (2.5 km)
    RouteAPI-->>User: Draw route on map

    par Get Traffic & ETA in Parallel
        RouteAPI->>TrafficAPI: Get traffic for route segments
        TrafficAPI->>TrafficCache: GET traffic:speed:{segment_ids}
        TrafficCache-->>TrafficAPI: Real-time speeds (15 kmh, 25 kmh, ...)
        TrafficAPI-->>RouteAPI: Segment-wise speeds

        RouteAPI->>ETA_Service: Compute ETA<br/>(route, traffic, time_of_day)
        ETA_Service->>ETA_Service: Load XGBoost model
        ETA_Service->>ETA_Service: Extract features:<br/>distance, current_speeds, hour, day, weather
        ETA_Service->>ETA_Service: Predict duration<br/>Base: 12 min (free flow)<br/>With traffic: 18 min
        ETA_Service-->>RouteAPI: ETA = 10:48 AM (confidence: 0.85)
    end

    RouteAPI-->>User: Display route<br/>ETA: 18 mins<br/>Distance: 2.5 km<br/>Route colored by traffic

    User->>User: Start navigation (turn-by-turn)
    User->>RouteAPI: POST start_navigation (ride_id)
    RouteAPI-->>User: WebSocket connection for live updates

    par Real-time Navigation
        User->>User: Send location every 3 seconds
        RouteAPI->>RouteSvc: Check if off-route
        RouteSvc->>RouteSvc: If deviated > 50m, recalculate
        RouteSvc-->>RouteAPI: New route (if needed)
        RouteAPI-->>User: Updated directions + ETA

        Note over TrafficCache, User: Traffic updates every 5 min
        TrafficAPI->>TrafficCache: Update speeds for route
        TrafficAPI->>ETA_Service: Recalculate ETA
        ETA_Service-->>RouteAPI: New ETA estimate
        RouteAPI-->>User: "ETA now 19 mins" (updated)
    end

    User->>RouteAPI: Arrive at destination
    RouteAPI->>User: "You've arrived"
    RouteAPI->>User: "Would you like to add a review?"
```

#### Step-by-Step Text Flow
1. **Autocomplete**: User types "coffee"; Redis cached popular searches returned instantly
2. **POI Search**: Elasticsearch query filters by location proximity and ratings
3. **Place Details**: Full information (photos, hours, ratings) fetched from PostgreSQL
4. **Route Calculation**: Contraction Hierarchy algorithm computes shortest path (O(1) via precomputed)
5. **Traffic Integration**: Redis serves real-time speeds for each segment on route
6. **ETA Prediction**: XGBoost ML model combines distance, current speeds, time-of-day, historical patterns
7. **Navigation Start**: WebSocket established for real-time location streaming
8. **Recalculation**: Every 3s, server checks if user went off-route; reroutes if needed
9. **Traffic Updates**: Every 5 minutes, speeds refreshed; ETA recalculated
10. **Completion**: Arrival detected; optional review requested for POI improvement

---

## 6. Deep Dive: Critical Components

### Component 1: Routing Algorithm (Contraction Hierarchies vs Dijkstra)

**Challenge**: Compute shortest path across 100M road segments in <100ms for 50K concurrent requests

**Algorithm Comparison**:

```
Dijkstra (Baseline):
  Time Complexity: O((V + E) log V) where V = nodes, E = edges
  For NYC: V = 100K nodes, E = 200K edges
  Time: ~100-200ms per query
  Problem: Too slow for 50K RPS

A* (Heuristic):
  Time Complexity: O(V log V) with good heuristic
  Heuristic: Straight-line distance to destination
  Time: ~50-100ms per query (2-4x faster)
  Problem: Still too slow, hard to improve heuristic for large graphs

Contraction Hierarchies (Google Maps approach):
  Preprocessing (offline):
    1. Identify important nodes (junctions, landmarks)
    2. Contract unimportant nodes (degree <5)
    3. Precompute distances between important nodes
    4. Build hierarchy with shortcuts

  Query (online):
    1. Bidirectional search from source and destination
    2. Stop when reaching "contracted" node
    3. Use precomputed paths for shortcuts
    4. Reconstruct route

  Time Complexity: <1ms per query!
  Trade-off: Preprocessing time (1-2 hours for global graph)

Hub Labels (Alternative):
  Even faster: <100 microseconds per query
  Trade-off: High space complexity (50-100x graph size)
  Used by: Graph search (Waze, HERE)
```

**Implementation** (Pseudo-code):
```python
class ContractionHierarchy:
    def __init__(self, graph):
        self.graph = graph
        self.precomputed_paths = {}

    def preprocess(self):
        """Build contraction hierarchy (offline)"""
        # Identify important nodes (junctions with degree > 5)
        important_nodes = [
            n for n in self.graph.nodes
            if len(self.graph.adjacency[n]) > 5
        ]

        # Precompute shortest paths between important nodes
        for source in important_nodes:
            distances = dijkstra(self.graph, source)
            for target in important_nodes:
                self.precomputed_paths[(source, target)] = distances[target]

    def query(self, source, destination):
        """Find shortest path (online, <1ms)"""
        # Map source/destination to nearest important nodes
        source_important = nearest_important_node(source)
        dest_important = nearest_important_node(destination)

        # Lookup precomputed path
        if (source_important, dest_important) in self.precomputed_paths:
            return self.precomputed_paths[(source_important, dest_important)]

        # For rare routes, run Dijkstra
        return dijkstra(self.graph, source, destination)

def nearest_important_node(location, max_distance_m=500):
    """Find nearest important junction within 500m"""
    # Use spatial index to find candidates
    candidates = spatial_index.radius_query(location, 500)
    return min(candidates, key=lambda n: distance(location, n))
```

**Caching Strategy**:
```
Cache popular routes (top 1% of queries):
  Key: "{source_important}:{dest_important}"
  Value: {distance, polyline, duration}

Redis Set of popular routes:
  Popular routes: NYC Penn Station → JFK (100K queries/day)
  Cached in Redis (TTL: 1 hour)
  Hit ratio: 30-50% of queries

For unpopular routes:
  Calculate Dijkstra or CH on-demand
  Cache result for 5 minutes (in case of repeats)
```

**Trade-offs**:
| Algorithm | Query Time | Preprocessing | Memory | Complexity |
|-----------|------------|---------------|--------|-----------|
| Dijkstra | 100-200ms | None | 1x | Simple |
| A* | 50-100ms | Light | 1x | Medium |
| Contraction Hierarchies | <1ms | 1-2 hours | 5x | High |
| Hub Labels | <0.1ms | 10-20 hours | 50-100x | Very High |
| Google Maps | <100ms | Heavy | Custom | Custom |

**Recommendation**: **Contraction Hierarchies + caching for popular routes**

---

### Component 2: Traffic Speed Aggregation & Real-Time Updates

**Challenge**: Aggregate speed data from 500K sensors every 5 seconds, serve to 100K RPS traffic queries

**Data Collection** (Sources):
```
1. GPS from Users (~10% opt-in):
   - 500K concurrent users sharing location
   - Speed computed from GPS trajectory
   - Aggregated to road segment (500m chunks)

2. Connected Vehicles:
   - Real-time speed from car telemetry (Tesla, BMW, etc.)
   - Higher quality (vehicle-level precision)
   - Coverage: major highways, urban areas

3. Traffic Sensors:
   - Inductive loops (fixed sensors on roads)
   - Radar/LiDAR for vehicle detection
   - High precision, lower coverage

4. Third-party data:
   - Waze, HERE, TomTom (data exchange partnerships)
   - Incident reports (accidents, road closures)
   - Public transit data (bus speeds)
```

**Speed Aggregation Pipeline**:
```
┌────────────────────────────────────────────┐
│ Data Ingestion (Streaming)                  │
│ • GPS traces from users (real-time)         │
│ • Map-match to road segments                │
│ • Extract velocity                          │
│ • Publish to Kafka                          │
└────────────┬─────────────────────────────────┘
             │ (~500K speed samples/min)
┌────────────▼─────────────────────────────────┐
│ Kafka Topic: speed_updates                   │
│ Partitioned by segment_id                    │
│ Retention: 24 hours (for replay)             │
└────────────┬─────────────────────────────────┘
             │
    ┌────────▼──────────────┐
    │ Flink Streaming       │
    │ Aggregation Job       │
    │                       │
    │ For each segment_id:  │
    │  1. Collect speeds    │
    │     in 1-min window   │
    │  2. Filter outliers   │
    │     (IQR filter)      │
    │  3. Compute median    │
    │     + percentiles     │
    │  4. Classify traffic: │
    │     light/mod/heavy   │
    │  5. Publish to Redis  │
    │                       │
    │ Latency: ~5 sec       │
    └────────┬──────────────┘
             │
    ┌────────▼──────────────────────┐
    │ Redis Hash (Real-time cache)   │
    │                                │
    │ Key: traffic:speed:{segment_id}│
    │ Value: {                       │
    │   "speed_kmh": 15,             │
    │   "speed_percentile_50": 18,   │
    │   "speed_percentile_90": 22,   │
    │   "congestion": "heavy",       │
    │   "timestamp": "...",          │
    │   "sample_size": 450           │
    │ }                              │
    │                                │
    │ Expiry: 2 hours                │
    └────────┬──────────────────────┘
             │
    ┌────────▼──────────────────────┐
    │ Traffic API (Responses)        │
    │ • Cache hit in <5ms            │
    │ • Serve to maps app            │
    │ • Color-code on UI             │
    │   Green: 0-30 kmh              │
    │   Yellow: 30-40 kmh            │
    │   Red: 40-50 kmh               │
    │   Dark Red: >50 kmh            │
    └────────────────────────────────┘
```

**Outlier Filtering** (Remove erroneous data):
```python
def filter_outliers(speeds):
    """Remove spurious speed samples using IQR method"""
    q1 = percentile(speeds, 25)
    q3 = percentile(speeds, 75)
    iqr = q3 - q1

    # Remove speeds outside 1.5 * IQR
    lower_bound = q1 - 1.5 * iqr
    upper_bound = q3 + 1.5 * iqr

    filtered = [s for s in speeds if lower_bound <= s <= upper_bound]
    return filtered

# Example:
# Raw speeds: [10, 12, 15, 18, 200, 22, 15, 16]
#   (200 is outlier - sensor error)
# After filtering: [10, 12, 15, 18, 22, 15, 16]
# Median: 15 kmh
```

**Traffic Color Coding** (Real-time UI):
```
Congestion Algorithm:
  Congestion Level = 1 - (current_speed / free_flow_speed)

  If current_speed / free_flow_speed > 0.75:
    Color: Green (light traffic)
  Else if > 0.5:
    Color: Yellow (moderate)
  Else if > 0.25:
    Color: Orange (heavy)
  Else:
    Color: Red (stopped)

  Example:
    Free flow: 50 kmh (typical speed on this road)
    Current: 15 kmh
    Ratio: 15/50 = 0.3 → Red (traffic jam)
```

**Trade-offs**:
| Approach | Pros | Cons |
|----------|------|------|
| **Raw speed** | Accurate | Affected by outliers, high variance |
| **Median (IQR filter)** | Robust to outliers | Loses peak info |
| **Percentile-based** | Shows distribution | Higher memory |
| **Kalman filter** | Smooths noise | Complex, harder to explain |
| **Google's hybrid** | Combines multiple sources | Complex tuning |

**Recommendation**: **Median with IQR filtering + percentile distribution**

---

### Component 3: ETA Prediction (Machine Learning Model)

**Challenge**: Predict arrival time within 15% accuracy for diverse conditions (time, weather, events)

**Feature Engineering**:
```python
def extract_features(route, current_time, historical_data):
    """Extract features for ETA prediction"""

    features = {
        # Route features
        'distance_km': route.distance_km,
        'num_turns': len(route.turns),
        'num_traffic_lights': count_traffic_lights(route),
        'highway_ratio': highway_distance / total_distance,

        # Traffic features
        'avg_current_speed': avg(route.current_speeds),
        'speed_variance': variance(route.current_speeds),
        'congestion_level': classify_congestion(route),

        # Temporal features
        'hour_of_day': current_time.hour,
        'day_of_week': current_time.weekday(),
        'is_holiday': is_holiday(current_time),
        'is_rush_hour': hour_of_day in [8, 9, 17, 18],

        # Historical features
        'median_duration_this_hour': historical[route_id][hour],
        'median_duration_this_day': historical[route_id][day],
        'percentile_90_duration': historical[route_id]['p90'],

        # Weather features
        'is_rainy': weather.precipitation > 2,
        'is_snowy': weather.snow > 0,
        'temperature': weather.temperature,

        # Event features
        'major_event_nearby': events.has_major_event(route.bbox),
        'road_closure_count': incidents.count_closures(route)
    }

    return features

# Example features for NYC to JFK:
# {
#   'distance_km': 25,
#   'hour_of_day': 10,  # 10 AM
#   'is_rush_hour': False,
#   'day_of_week': 2,  # Tuesday
#   'is_holiday': False,
#   'avg_current_speed': 28,
#   'median_duration_this_hour': 45,  # minutes
#   'is_rainy': True,
#   'major_event_nearby': False
# }
```

**Model Training** (XGBoost):
```python
import xgboost as xgb

# Training data: Historical trips
# 500M daily trips × 7 days = 3.5B samples
# Sample: 100M trips with labels (actual_duration)

X = features  # [distance, hour, speed, ...]
y = actual_duration  # in minutes

# XGBoost model
model = xgb.XGBRegressor(
    n_estimators=100,
    max_depth=8,
    learning_rate=0.1,
    objective='reg:squarederror'  # RMSE loss
)

model.fit(X, y)

# Evaluation metrics:
# MAE: 3 minutes (mean absolute error)
# RMSE: 4.5 minutes
# Accuracy (within 15%): 85%
```

**Prediction** (Real-time):
```python
def predict_eta(route, current_time, weather):
    """Predict ETA for a route"""
    features = extract_features(route, current_time, historical_data)

    # Load pretrained model
    model = load_model('eta_model_v5')

    # Predict duration (in minutes)
    predicted_duration_min = model.predict([features])[0]

    # Compute ETA
    eta = current_time + timedelta(minutes=predicted_duration_min)

    # Compute confidence (model uncertainty)
    # Lower variance in predictions → higher confidence
    confidence = compute_confidence(model, features)

    return {
        'eta': eta,
        'duration_minutes': predicted_duration_min,
        'confidence': confidence  # 0-1 scale
    }

# Example:
# Current time: 10:30 AM
# Route: NYC to JFK (25 km)
# Model prediction: 45 minutes
# ETA: 11:15 AM
# Confidence: 0.85 (±15% range: 38-52 minutes)
```

**Model Retraining** (Continuous):
```
Feedback Loop:
  1. Rider completes trip
  2. Actual duration recorded
  3. Compare prediction vs actual
  4. If error > 20%, log as training example
  5. Weekly: Retrain model with new data

Monitoring:
  Track prediction accuracy by:
    - Route (some routes more predictable)
    - Time of day (rush hour harder)
    - Weather condition
    - Trip distance

Alert if accuracy drops >5%:
    → Model degradation (retrain immediately)
```

**Trade-offs**:
| Model | Accuracy | Speed | Interpretability |
|-------|----------|-------|------------------|
| Linear regression | 70% | <1ms | High |
| Decision tree | 75% | <1ms | High |
| Random forest | 82% | <5ms | Medium |
| XGBoost | 85% | <5ms | Medium |
| Deep learning | 87% | 50ms | Low |
| Hybrid (Google) | 88% | <10ms | Custom |

**Recommendation**: **XGBoost with continuous retraining**

---

## 7. Scalability & Performance

### Scaling Per Layer

#### Search API
- **Throughput**: 67K RPS
- **Per server**: 5K RPS (Elasticsearch node)
- **Needed**: 15 Elasticsearch nodes
- **Hardware**: r5.4xlarge (16 vCPU, 128 GB RAM)

#### Routing API
- **Throughput**: 50K RPS
- **Per server**: 500 RPS (CH algorithm limited by I/O)
- **Needed**: 100 servers
- **Hardware**: c5.2xlarge (8 vCPU, 16 GB) + SSD for graph
- **Optimization**: Load graph into memory, use memory-mapped files

#### Traffic API
- **Throughput**: 100K RPS
- **Per server**: 50K RPS (Redis in-memory)
- **Needed**: 2 Redis nodes (1 primary, 1 replica for HA)
- **Hardware**: r5.24xlarge (96 vCPU, 768 GB RAM)

#### ETA Service
- **Throughput**: 50K RPS
- **Per server**: 10K RPS (XGBoost inference)
- **Needed**: 5 servers
- **Hardware**: c5.xlarge + GPU (optional for deep learning)

### Performance Optimizations

1. **Query Result Caching** (Redis):
   - Cache popular searches: "coffee", "gas station", "hospital"
   - Hit ratio: ~20% (reduces load)

2. **Polyline Compression** (Encoded Polyline):
   ```
   Original: [[40.7128, -74.0060], [40.7160, -73.9940], ...]
   Compressed: "_p~iF~ps|U_ulLnnqC_mqNvxq`@"

   Compression: 10:1 ratio
   Reduces bandwidth: 10 KB → 1 KB per route
   ```

3. **Map Tile Caching**:
   - Cache tiles in CDN (Cloudflare, Akamai)
   - Tile expiry: 30 days (map changes monthly)
   - Hit ratio: >95% (popular areas cached)

4. **Batching**:
   - Combine 10 ETA requests into single model inference
   - Latency: 10ms → 15ms (small increase)
   - Throughput: 2x increase (10 requests in same time)

5. **Load Balancing**:
   - Round-robin DNS for read-only APIs (Search, Traffic)
   - Sticky sessions for Routing (graph locality)

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios

| Failure | Impact | Detection | Mitigation |
|---------|--------|-----------|-----------|
| **Elasticsearch down** | Search doesn't work | Health check fails | Fallback to simple DB query (slower) |
| **Road graph corrupted** | Routing gives wrong results | Validation check fails | Rollback to previous version |
| **Traffic data stale** | ETA inaccurate (shows old speeds) | Data age >10 min | Use historical speeds (fallback) |
| **ETA model degrades** | Predictions off by >20% | Error rate monitoring | Rollback model, retrain |
| **Redis cluster split** | Partial users see old traffic | Redis sentinel detects | Auto-failover to replica |
| **Region outage** | Map service unavailable in area | All services down | Failover to secondary region |

### Circuit Breaker Pattern

```python
class RoutingCircuitBreaker:
    def __init__(self):
        self.failures = 0
        self.state = "CLOSED"

    def find_route(self, source, destination):
        if self.state == "OPEN":
            # Fall back to cached popular routes
            return self.get_cached_route(source, destination)

        try:
            return self.contraction_hierarchy.query(source, destination)
        except Exception:
            self.failures += 1
            if self.failures > 10:
                self.state = "OPEN"  # Stop trying for 1 minute
                alert_oncall("Routing service degraded")
            raise
```

---

## 9. Monitoring & Observability

### Key Metrics

| Metric | Target | Collection |
|--------|--------|-----------|
| **Search** | | |
| Search latency p99 | <500ms | Service logs |
| Search accuracy | >95% relevance | User rating |
| **Routing** | | |
| Route latency | <1s | Service logs |
| Route correctness | >99.9% | User feedback |
| **ETA** | | |
| ETA accuracy | Within ±15% | Trip duration comparison |
| ETA confidence | >85% | Model output |
| **Traffic** | | |
| Data freshness | <5 min old | Timestamp differential |
| Speed accuracy | Within 10% | Validation against sensors |

---

## 10. Trade-offs & Alternatives

### Decision Table

| Decision | Chosen | Alternatives | Reason |
|----------|--------|--------------|--------|
| **Graph Storage** | RocksDB (key-value) | PostgreSQL PostGIS, Neo4j | RocksDB: 50x compression, fast lookup |
| **Routing Algorithm** | Contraction Hierarchies | Dijkstra, A*, Hub Labels | CH: <1ms, good trade-off |
| **Search Index** | Elasticsearch | Solr, Lucene, native DB | Elasticsearch: distributed, fast |
| **ETA Model** | XGBoost | Deep learning, linear regression | XGBoost: fast, accurate, explainable |
| **Traffic Source** | User GPS + sensors | User GPS only, sensors only | Hybrid: better coverage + accuracy |
| **Caching** | Redis + CDN | In-memory DB, Memcached | Redis: fast, persistent option |
| **Tile Format** | Protocol Buffers | GeoJSON, XML | PB: 10x compression, fast parsing |

---

## 11. Summary

Google Maps is a global mapping and routing platform serving 500M+ daily users with 10M+ queries/minute. The architecture uses Elasticsearch for full-text POI search with geo-filtering; Contraction Hierarchies for sub-millisecond shortest-path routing; and Redis for caching real-time traffic speeds aggregated from 500K+ sensors every 5 minutes. XGBoost ML model predicts ETA with 85% accuracy within ±15% by combining distance, current traffic speeds, historical patterns, and temporal features. Road graph is stored compressed in RocksDB (50 GB), enabling fast node/edge lookup; map tiles (2 PB) are served from CDN with >95% hit rate. Streaming pipeline (Flink) aggregates GPS traces and sensor data into segment-wise speeds with outlier filtering. Reliability is achieved through circuit breakers (fallback to cached routes), multi-region deployment, and model versioning with automatic rollback.

---

## 12. References

1. **Contraction Hierarchies**: [Hub Labels and Contraction Hierarchies Paper](https://en.wikipedia.org/wiki/Contraction_hierarchies) — Fast shortest-path algorithms
2. **PostgreSQL PostGIS**: [PostGIS Documentation](https://postgis.net/) — Alternative geospatial approach
3. **Elasticsearch Geo Queries**: [Elasticsearch Geospatial Queries](https://www.elastic.co/guide/en/elasticsearch/reference/current/geo-queries.html) — Spatial search indexing
4. **XGBoost**: [XGBoost Documentation](https://xgboost.readthedocs.io/) — Gradient boosting for ETA prediction
5. **Polyline Encoding**: [Google Polyline Encoding Algorithm](https://developers.google.com/maps/documentation/utilities/polylinealgorithm) — Route compression
6. **Google Maps Tech Talks**: [Engineering at Scale](https://www.youtube.com/@GoogleStudents) — System design insights
7. **Distributed Systems**: [Designing Data-Intensive Applications](https://dataintensive.fund/) — Scalability, consistency
8. **Map Tile Standards**: [Web Mercator Projection](https://en.wikipedia.org/wiki/Web_Mercator_projection) — Mapping fundamentals
