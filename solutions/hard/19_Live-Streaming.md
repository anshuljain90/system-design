# System Design: Live Streaming Platform (Twitch)

## 1. Requirements Clarification

### Functional Requirements
- Streamers can broadcast live video/audio to viewers
- Real-time chat during live streams (viewer → streamer, viewer → viewer)
- Follow/subscribe to streamers (with badge notifications)
- Multiple bitrate options for viewers (480p, 720p, 1080p)
- Stream discovery (homepage feed, category browsing, search)
- Channel customization (profile, panels, alerts)
- Sub-only chat, message filtering (moderation)
- Clip creation (viewer saves 5-30s segment from stream)
- Video on-demand (VOD) - replay of past streams
- Raid/Host (send viewers from one stream to another)
- Stream scheduling and notifications

### Non-Functional Requirements
- **Scale**: 50M concurrent viewers, 10M concurrent streamers, 100M+ registered users
- **Latency**: <3 seconds (E2E stream-to-viewer latency)
- **Availability**: 99.95% uptime
- **Video Quality**: Adaptive streaming (480p-4K at 30-60 FPS)
- **Chat Scale**: 500K messages/second peak
- **Security**: RTMPS (encrypted RTMP), DDoS protection, account security
- **Regional**: Global coverage (150+ countries)

### Out of Scope
- Payment processing (focus on streaming infrastructure)
- Advanced moderation AI (basic keyword filtering)
- Spatial audio (Dolby Atmos)
- VR streaming

---

## 2. Back-of-the-Envelope Estimation

### Scale
- **Concurrent Viewers**: 50M peak
- **Concurrent Streamers**: 10M (1 streamer per 5 viewers on average)
- **Avg Viewers per Channel**: 5,000 (ranges 1-1M)
- **Avg Stream Duration**: 4 hours
- **RPS (Chat)**: 500K messages/sec peak
- **RPS (Ingest)**: 10M streams × 50 Mbps ingest = 500 Tbps ingress

### Bandwidth
- **Ingest Bandwidth**: 10M concurrent streamers × 5 Mbps (adaptive) = 50 Tbps
- **Egress Bandwidth**: 50M concurrent viewers × 3 Mbps average = 150 Tbps
- **Chat API**: 500K RPS × 1 KB = 500 Gbps
- **Total Peak**: ~300+ Tbps

### Storage
- **Live Streams to VOD**: 10M concurrent × 4 hours avg × 5 Mbps = 200 TB/day new VOD
- **VOD Retention**: 30 days hot + 365 days cold archive
- **30-day hot**: 200 TB/day × 30 = 6 PB
- **365-day archive**: 6 PB + 335 days = 200 PB (in Glacier)
- **Clip Storage**: 100K clips/day × 20 MB avg = 2 TB/day (7 days hot, 30 days cold)

### Compute
- **Transcoding Servers**: For ingest adaptation (streamers upload different bitrates)
  - 10M streams × 3 output bitrates (480p, 720p, 1080p) = 30M transcoding jobs
  - GPU transcoders: 10K instances × 30 jobs per instance = 300K jobs/min
  - Each streamer waits <10 seconds for first output
- **Chat Service**: 500K RPS / 50K RPS per server = 10K chat servers

---

## 3. API Design

### Ingestion API (Streamer → Platform)

**Start Stream** (HTTPS):
```
POST /api/v1/streams/start
Request:
{
  "user_id": "user:12345",
  "channel_id": "channel:67890",
  "stream_title": "Playing Elden Ring 🎮",
  "category": "gaming",
  "tags": ["elden-ring", "first-playthrough"],
  "is_mature_content": false,
  "thumbnail_url": "https://..."
}

Response:
{
  "stream_id": "stream:uuid",
  "ingest_server": "ingest-us-west-1.twitch.tv",
  "ingest_url": "rtmps://ingest-us-west-1.twitch.tv/live/",
  "stream_key": "xxxx-xxxx-xxxx-xxxx",  # Secret
  "backup_ingest_urls": [
    "rtmps://ingest-us-west-2.twitch.tv/live/",
    "rtmps://ingest-eu-west-1.twitch.tv/live/"
  ],
  "recommended_bitrates": [
    {"resolution": "1080p", "bitrate": "6000k", "fps": 60},
    {"resolution": "720p", "bitrate": "4500k", "fps": 60},
    {"resolution": "480p", "bitrate": "2500k", "fps": 30}
  ]
}
```

**Ingest Metadata** (WebSocket, during stream):
```
ws://metrics-us-west-1.twitch.tv:5222

Message: STREAM_METRICS (every 5 seconds)
{
  "stream_id": "stream:uuid",
  "stream_key": "xxxx",
  "bitrate_kbps": 5200,
  "fps": 59.9,
  "resolution": "1920x1080",
  "audio_bitrate": 160,
  "cpu_usage": 45,
  "dropped_frames": 2,
  "total_frames": 50000,
  "buffers_fill": [95, 90, 85],  # Per bitrate buffer
  "encoder": "obs-studio"
}

Response: (Server sends back)
{
  "status": "healthy",
  "recommended_bitrate": 5500,  # If dropping frames, recommend lower
  "timestamp": "2024-03-15T10:05:30Z"
}
```

### Playback API (Viewer → Platform)

**Get Playlist** (HLS/DASH manifest):
```
GET /playlist/{channel_id}/playlist.m3u8

Response (HLS):
#EXTM3U
#EXT-X-STREAM-INF:BANDWIDTH=6000000,RESOLUTION=1920x1080,CODECS="avc1.42e01e,mp4a.40.2"
https://d-xxxxx.twitch.tv:443/vod-xxxx/1080p60/index-dvr.m3u8

#EXT-X-STREAM-INF:BANDWIDTH=4500000,RESOLUTION=1280x720,CODECS="avc1.42e01e,mp4a.40.2"
https://d-xxxxx.twitch.tv:443/vod-xxxx/720p60/index-dvr.m3u8

#EXT-X-STREAM-INF:BANDWIDTH=2500000,RESOLUTION=854x480,CODECS="avc1.42e01e,mp4a.40.2"
https://d-xxxxx.twitch.tv:443/vod-xxxx/480p30/index-dvr.m3u8

(Live streams use DVR - Dynamic Variant Resource)
```

**Get Stream Info**:
```
GET /api/v1/streams/{stream_id}

Response:
{
  "stream_id": "stream:uuid",
  "channel_id": "channel:67890",
  "user_id": "user:12345",
  "stream_title": "Playing Elden Ring",
  "category": "gaming",
  "tags": ["elden-ring", "first-playthrough"],
  "viewer_count": 156234,
  "started_at": "2024-03-15T10:00:00Z",
  "uptime_seconds": 300,
  "thumbnail_url": "https://...",
  "is_live": true,
  "language": "en"
}
```

### Chat API

**Send Message**:
```
WebSocket: ws://chat-us-west-1.twitch.tv/chat

Message: SEND_MESSAGE
{
  "type": "SEND_MESSAGE",
  "channel_id": "channel:67890",
  "user_id": "user:12345",
  "text": "Great stream!",
  "emotes": [{
    "id": "emote:12",
    "positions": [[0, 4]]  # "Kap" emote at char 0-4
  }]
}

Response: MESSAGE_SENT
{
  "message_id": "msg:uuid",
  "timestamp": "2024-03-15T10:05:30.123Z",
  "nonce": "abc123"  # For deduplication
}

Broadcast to all viewers in channel:
{
  "type": "MESSAGE",
  "channel_id": "channel:67890",
  "message_id": "msg:uuid",
  "user_id": "user:12345",
  "username": "streamer_fan_123",
  "display_name": "Streamer Fan 123",
  "user_color": "#FF0000",
  "badges": [{"type": "subscriber", "version": "1"}],
  "text": "Great stream!",
  "emotes": [...],
  "timestamp": "2024-03-15T10:05:30.123Z"
}
```

**Get Chat History**:
```
GET /api/v1/channels/{channel_id}/chat/messages?limit=100&cursor=msg:uuid

Response:
{
  "messages": [
    {
      "message_id": "msg:uuid1",
      "user_id": "user:111",
      "username": "user_111",
      "text": "nice",
      "timestamp": "2024-03-15T10:05:00Z",
      "badges": []
    },
    ...
  ],
  "cursor": "msg:uuid100"  # For pagination
}
```

---

## 4. Data Model / Schema Design

### Database Choice
- **Stream Metadata**: **PostgreSQL** (stream info, start/end times, vod status)
- **Real-time Chat**: **DynamoDB** + **Kafka** (high write throughput)
- **User Sessions**: **Redis** (viewer state, live connections)
- **Ingest State**: **Redis** (streamer bitrates, frame drops)
- **Analytics**: **ClickHouse** (time-series queries)
- **VOD Metadata**: **DynamoDB** (clips, segments, durations)

### Entity Schemas

**Streams Table (PostgreSQL)**
```sql
CREATE TABLE streams (
  stream_id UUID PRIMARY KEY,
  channel_id UUID NOT NULL,
  user_id VARCHAR(50) NOT NULL,
  stream_title VARCHAR(255),
  category VARCHAR(100),
  tags TEXT[],
  status ENUM('live', 'ended', 'interrupted', 'scheduled'),
  started_at TIMESTAMP,
  ended_at TIMESTAMP,
  duration_seconds INT,
  viewer_count INT DEFAULT 0,
  average_bitrate INT,
  peak_bitrate INT,
  is_mature BOOLEAN DEFAULT false,
  language VARCHAR(10),
  recording_enabled BOOLEAN DEFAULT true,
  vod_id UUID,  # Reference to stored VOD
  created_at TIMESTAMP,
  updated_at TIMESTAMP
);

CREATE INDEX idx_streams_channel_started ON streams(channel_id, started_at DESC);
CREATE INDEX idx_streams_category_viewers ON streams(category, viewer_count DESC);
CREATE INDEX idx_streams_live ON streams(status) WHERE status = 'live';
```

**Stream Ingest State (Redis, TTL: stream duration + 5 min)**
```
Key: ingest:{stream_id}
TTL: 5 minutes (auto-cleanup if disconnected)

{
  "stream_id": "stream:uuid",
  "stream_key": "xxxx",
  "user_id": "user:12345",
  "ingest_server": "ingest-us-west-1.twitch.tv",
  "last_heartbeat": 1710498300,
  "bitrate_kbps": 5200,
  "fps": 59.9,
  "resolution": "1920x1080",
  "audio_bitrate": 160,
  "dropped_frames": 2,
  "total_frames": 50000,
  "buffer_health": [95, 90, 85],  # Per output bitrate
  "encoder": "obs-studio",
  "network_quality": "excellent"
}
```

**Chat Messages (DynamoDB + Kafka)**
```
DynamoDB Schema:
PK: channel_id
SK: timestamp#message_id

{
  "channel_id": "channel:67890",
  "timestamp": "2024-03-15T10:05:30.123Z",
  "message_id": "msg:uuid",
  "user_id": "user:12345",
  "username": "streamer_fan_123",
  "display_name": "Streamer Fan 123",
  "text": "Great stream!",
  "emotes": [{"id": "emote:12", "positions": [[0, 4]]}],
  "badges": [{"type": "subscriber", "version": "1"}],
  "user_color": "#FF0000",
  "moderation_status": "approved",  # "approved", "rejected", "flagged"
  "reply_to_message_id": null,  # For threaded chat
  "ttl": 604800  # 7 days (DynamoDB auto-delete older)
}

Kafka Topic: chat-messages
  Key: channel_id (partition by channel for ordering)
  Value: Chat message JSON (for real-time subscribers)
```

**Clips Table (DynamoDB)**
```
PK: clip_id
SK: created_at

{
  "clip_id": "clip:uuid",
  "channel_id": "channel:67890",
  "user_id": "user:12345",
  "creator_id": "user:999",
  "stream_id": "stream:uuid",
  "title": "Epic Moment!",
  "description": "Best part of the stream",
  "duration_seconds": 10,
  "start_time_in_stream": 1200,  # Offset in seconds
  "view_count": 5000,
  "like_count": 234,
  "clip_url": "s3://clips/clip:uuid/clip.mp4",
  "thumbnail_url": "s3://clips/clip:uuid/thumbnail.jpg",
  "created_at": "2024-03-15T10:10:00Z",
  "expires_at": "2024-04-14T10:10:00Z",  # 30 days TTL
  "is_deleted": false
}
```

**VOD Segments (DynamoDB, for low-latency lookup)**
```
PK: vod_id
SK: segment_number

{
  "vod_id": "vod:uuid",
  "stream_id": "stream:uuid",
  "segment_number": 0,
  "duration_seconds": 10,
  "s3_path_1080p": "s3://vods/vod:uuid/1080p/segment-0000.ts",
  "s3_path_720p": "s3://vods/vod:uuid/720p/segment-0000.ts",
  "s3_path_480p": "s3://vods/vod:uuid/480p/segment-0000.ts",
  "checksum": "sha256:abc123...",
  "created_at": "2024-03-15T14:05:00Z",
  "archive_status": "hot"  # "hot" (S3), "cold" (Glacier)
}
```

**Viewer Sessions (Redis)**
```
Key: viewer:{user_id}:{session_id}
TTL: 24 hours

{
  "user_id": "user:54321",
  "session_id": "session:uuid",
  "channel_id": "channel:67890",
  "stream_id": "stream:uuid",
  "join_time": 1710498000,
  "last_heartbeat": 1710498300,
  "video_bitrate": "720p60",  # Selected quality
  "watch_time_seconds": 300,
  "device": "web",
  "geolocation": "US-CA",
  "buffer_time": 2500  # Milliseconds
}
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌──────────────────────────────────────────────────────────────┐
│                    Streamer Client (OBS)                      │
│              Upload 1-6 Mbps (adaptive bitrate)              │
└──────────────────────┬───────────────────────────────────────┘
                       │ (RTMPS)
        ┌──────────────┼──────────────┐
        │              │              │
    ┌───▼────┐    ┌────▼─────┐  ┌────▼─────┐
    │ Ingest │    │ Ingest   │  │ Ingest   │
    │ Server │    │ Server   │  │ Server   │
    │ (US)   │    │ (EU)     │  │ (APAC)   │
    │ RTMP   │    │ RTMP     │  │ RTMP     │
    │ Port   │    │ Port     │  │ Port     │
    │ 1935   │    │ 1935     │  │ 1935     │
    └───┬────┘    └────┬─────┘  └────┬─────┘
        │              │              │
        └──────────────┼──────────────┘
                       │ (Normalize bitrate, transcode)
        ┌──────────────┼──────────────┐
        │              │              │
    ┌───▼────────┐ ┌──▼──────────┐ ┌─▼──────────┐
    │ Transcoding│ │ Transcoding │ │Transcoding │
    │ Fleet (US) │ │ Fleet (EU)  │ │Fleet(APAC) │
    │            │ │             │ │            │
    │ GPU/CPU:   │ │ GPU/CPU:    │ │GPU/CPU:    │
    │ 480p       │ │ 480p        │ │480p        │
    │ 720p60     │ │ 720p60      │ │720p60      │
    │ 1080p60    │ │ 1080p60     │ │1080p60     │
    └───┬────────┘ └──┬──────────┘ └─┬──────────┘
        │             │              │
        └─────────────┼──────────────┘
                      │ (HLS segments, 2-10s latency)
        ┌─────────────┼──────────────┐
        │             │              │
    ┌───▼──────┐ ┌────▼─────┐  ┌────▼─────┐
    │CDN Edge  │ │ CDN Edge │  │CDN Edge  │
    │(Akamai)  │ │ (Akamai) │  │(Akamai)  │
    │ 225 TB   │ │ 225 TB   │  │ 225 TB   │
    │ Cache    │ │ Cache    │  │ Cache    │
    └───┬──────┘ └────┬─────┘  └────┬─────┘
        │             │              │
        └─────────────┼──────────────┘
                      │
           ┌──────────┼──────────┐
           │          │          │
        ┌──▼──┐  ┌────▼────┐ ┌─▼─────┐
        │Chat │  │Signaling│ │Config │
        │Server (WebSocket)  │Server  │
        │500K │  │100K     │ │10K    │
        │RPS  │  │RPS      │ │RPS    │
        └──┬──┘  └────┬────┘ └─┬─────┘
           │          │        │
        ┌──▼──────────▼────────▼──────┐
        │      Data Layer (Global)     │
        │                              │
        │ ┌──────────┐  ┌──────────┐   │
        │ │PostgreSQL│  │DynamoDB  │   │
        │ │(Streams) │  │(Chat,VOD)│   │
        │ └──────────┘  └──────────┘   │
        │                              │
        │ ┌──────────┐  ┌──────────┐   │
        │ │Redis     │  │Kafka     │   │
        │ │(Sessions)│  │(Chat     │   │
        │ │Ingest    │  │ stream)  │   │
        │ │State)    │  │          │   │
        │ └──────────┘  └──────────┘   │
        │                              │
        │ ┌──────────┐  ┌──────────┐   │
        │ │S3 (VOD)  │  │Elasticsearch│
        │ │ 6 PB hot │  │(Search) │   │
        │ │200 PB    │  │          │   │
        │ │archive   │  │          │   │
        │ └──────────┘  └──────────┘   │
        └──────────────────────────────┘
```

### Component Table

| Component | Technology | Role | Scale |
|-----------|------------|------|-------|
| **RTMP Ingest** | Nginx RTMP | Receive streamer upload | 100K concurrent per server |
| **Transcoding** | FFmpeg (GPU/CPU) | Convert to multiple bitrates | 10K concurrent instances |
| **HLS Segmentation** | Mist, Gstreamer | Create 2-10s segments, manifests | 10M streams per fleet |
| **CDN** | Akamai, CloudFront | Edge caching, low-latency delivery | 1000+ edge nodes globally |
| **Chat** | Go/Rust service (WebSocket) | Message routing, filtering | 500K RPS per server |
| **Chat Storage** | DynamoDB + Kafka | Persistent + streaming | Auto-scaling |
| **VOD Storage** | S3 (multi-region) | Video archive, clips | 200 PB + 6 PB hot |
| **Metadata DB** | PostgreSQL | Stream info, analytics | 10K QPS per replica |
| **Session Cache** | Redis | Viewer state, live bitrate selection | 100G per region |
| **Analytics** | ClickHouse | Viewer metrics, stream health | Time-series columnar |

### Core Workflow

#### Streamer Begins Broadcasting → Viewers Watch with Adaptive Bitrate

```mermaid
sequenceDiagram
    participant Streamer as Streamer<br/>(OBS)
    participant Ingest as Ingest<br/>Server
    participant Transcode as Transcoding<br/>Fleet
    participant CDN as CDN Edge
    participant Viewer as Viewer<br/>(Browser)
    participant Chat as Chat<br/>Service
    participant Metadata as Metadata<br/>DB

    Streamer->>Ingest: Connect RTMPS (stream_key)
    Ingest->>Ingest: Authenticate stream_key
    Ingest->>Metadata: Update stream status to "live"
    Metadata->>Metadata: Insert stream metadata
    Metadata-->>Ingest: Acknowledgment

    Streamer->>Ingest: Stream video (H.264 1080p 6 Mbps)
    Streamer->>Ingest: Stream audio (AAC 160 Kbps)

    Ingest->>Ingest: Buffer incoming packets (2s buffer)
    Ingest->>Transcode: Send video chunk to transcoding fleet

    Transcode->>Transcode: Decode H.264 frame
    Transcode->>Transcode: Scale to 720p, 480p resolutions
    Transcode->>Transcode: Encode multiple bitrates:<br/>1080p 6M, 720p 4.5M, 480p 2.5M

    Transcode->>CDN: Push HLS segments (.ts files)
    Note over CDN: Segment 0 (2s): [1080p, 720p, 480p variants]<br/>Generate manifest.m3u8<br/>Cache for 24 hours

    Viewer->>CDN: GET playlist for channel
    CDN-->>Viewer: playlist.m3u8 (lists 3 bitrate options)

    Viewer->>Viewer: Measure bandwidth (WebRTC REMB estimation)
    Viewer->>Viewer: Select 720p60 (4.5 Mbps available)

    Viewer->>CDN: GET segment 0 (720p variant)
    CDN->>CDN: Cache hit (segment cached from transcoding)
    CDN-->>Viewer: segment-0.ts (2 seconds video)

    Viewer->>Viewer: Decode H.264, render

    par Chat in parallel
        Viewer->>Chat: Send message "Great stream!"
        Chat->>Chat: Validate + moderate
        Chat->>Metadata: Store message
        Chat->>Chat: Broadcast to all viewers in channel
        Chat-->>Viewer: Message echoed back + other viewers' messages
    end

    Note over Streamer, Viewer: Latency breakdown:<br/>Streamer encodes (100ms)<br/>Ingest buffer (2000ms)<br/>Transcoding (1000ms)<br/>Segmentation (2000ms)<br/>CDN delivery (500ms)<br/>Client buffer (2000ms)<br/>Total: ~7.6s (acceptable for live)

    Viewer->>Viewer: Monitor buffer level
    Note over Viewer: Buffer at 8 segments (16s of video)<br/>If buffer drops below 3 segments:<br/>Switch to lower bitrate (480p)

    Streamer->>Ingest: (after 2 hours) Stop streaming
    Ingest->>Ingest: Flush remaining packets, close connection
    Ingest->>Metadata: Update stream status to "ended"
    Ingest->>CDN: Signal stream end (final manifest)

    Metadata->>Metadata: Trigger VOD processing
    Metadata->>Transcode: Start VOD transcoding job
    Transcode->>Transcode: Combine all segments into single MP4
    Transcode->>S3: Upload VOD file (2 hour stream)
    S3-->>Metadata: VOD stored, retrieve URL
    Metadata->>Metadata: Make VOD available on channel
```

#### Step-by-Step Text Flow
1. **Stream Start**: Streamer connects with RTMP(S) to ingest server; validates stream key against database
2. **Metadata Update**: Stream marked "live" in PostgreSQL; viewers can discover it
3. **Ingest Buffering**: Ingest server buffers 2 seconds of video, preventing jitter from streamer's encoder
4. **Transcoding**: Video sent to transcoding fleet (regional) for parallel encoding to multiple bitrates
5. **Segmentation**: Transcoded streams split into 2-10 second HLS segments, manifest generated
6. **CDN Push**: Segments proactively pushed to edge cache (Akamai), not pulled on-demand
7. **Playlist Delivery**: Viewers request manifest (playlist.m3u8) which lists all bitrate options
8. **Adaptive Selection**: Client measures bandwidth, selects optimal bitrate for smooth playback
9. **Segment Fetch**: Client downloads segments from CDN edge (sub-500ms latency)
10. **Chat Parallel**: Chat messages routed via WebSocket, stored in DynamoDB, broadcast to all viewers
11. **Stream End**: Ingest closes; metadata marks stream as ended; VOD processing begins asynchronously
12. **VOD Storage**: All segments combined into single MP4, stored in S3 multi-region

---

## 6. Deep Dive: Critical Components

### Component 1: Ingest Optimization & Failover

**Challenge**: Accept 10M concurrent RTMP streams, normalize variable quality to consistent bitrate ladder

**Ingest Server Architecture**:
```
┌─────────────────────────────────────────────────┐
│      RTMPS Listener (TCP Port 1935)              │
│      • TLS 1.3 encryption                        │
│      • Accept up to 10K concurrent connections  │
│      • Connection pooling (low memory)           │
└─────────────────────────────────────────────────┘
         │ (RTMP packets: audio/video frames)
┌────────▼──────────────────────────────────────┐
│      RTMP Parser                               │
│  • Parse FLV format (NALU for H.264)          │
│  • Extract timestamps, payload                 │
│  • Drop B-frames if bitrate too high          │
└────────┬──────────────────────────────────────┘
         │
┌────────▼──────────────────────────────────────┐
│    Buffering & Rate Limiting (Jitter Buffer)  │
│  • Accumulate 2 seconds of video              │
│  • Smooth out network jitter                  │
│  • Monitor ingest bitrate                     │
│  • Detect packet loss, trigger redundancy     │
└────────┬──────────────────────────────────────┘
         │
    ┌────▼─────────────────────────────┐
    │  Bitrate Adaptation Decision      │
    │                                   │
    │  Input bitrate: 6 Mbps detected  │
    │  If > 5 Mbps: Transcode to all   │
    │  If 2-5 Mbps: Transcode to 720p+ │
    │  If < 2 Mbps: Transcode to 480p  │
    │                                   │
    │  Add transcoding job metadata:    │
    │  priority=1, deadline=now+500ms   │
    └────┬─────────────────────────────┘
         │
┌────────▼──────────────────────────────────────┐
│   Transcoding Queue (Kafka topic)              │
│   Topic: ingest-{region}                      │
│   Partition by stream_id (ordering guarantee)│
└────────┬──────────────────────────────────────┘
         │
    ┌────┴──────────────────────────┐
    │  Failover & Redundancy        │
    │                               │
    │  Stream fails on ingest-us-1: │
    │  ├─ Trigger alert (10s)       │
    │  ├─ Reroute to ingest-us-2    │
    │  ├─ Persist in Redis (5 min)  │
    │  └─ Replay lost frames        │
    │                               │
    │  Backup ingest URL provided   │
    │  to streamer at session start │
    └───────────────────────────────┘
```

**Bitrate Adaptation Logic**:
```python
class IngestionBitrateController:
    def __init__(self):
        self.measured_bitrate = 0
        self.packet_loss = 0
        self.jitter = 0

    def calculate_transcoding_config(self):
        """Determine what outputs to generate based on ingest quality"""

        # Measure over 5-second window
        if self.measured_bitrate > 5000:  # >5 Mbps
            return {
                'outputs': ['1080p60', '720p60', '480p30'],
                'priority': 'high'
            }
        elif self.measured_bitrate > 3000:  # 3-5 Mbps
            return {
                'outputs': ['720p60', '480p30'],
                'priority': 'medium'
            }
        elif self.measured_bitrate > 1500:  # 1.5-3 Mbps
            return {
                'outputs': ['480p30'],
                'priority': 'low'
            }
        else:  # <1.5 Mbps (mobile data)
            return {
                'outputs': ['360p30'],
                'priority': 'ultra_low'
            }

    def handle_ingest_error(self, error_type):
        """Graceful degradation on streamer issues"""

        if error_type == 'packet_loss' and self.packet_loss > 5:
            # Request streamer reduce bitrate
            return {'recommendation': 'reduce_bitrate_20_percent'}
        elif error_type == 'jitter' and self.jitter > 100:
            # Enable FEC or request retransmission
            return {'action': 'enable_fec_encoding'}
        elif error_type == 'buffer_overflow':
            # Drop B-frames to make space
            return {'action': 'drop_b_frames'}
```

**Failover Strategy**:
```
Stream Ingest Loss Detection (triggered if no packets for 30s):

1. Streamer's OBS detects disconnect
   └─ Automatically tries backup ingest URL (provided at session start)

2. If primary ingest server fails:
   └─ Secondary ingest takes over within 5 seconds
   └─ Shared state in Redis: {stream_id} → {ingest_server_primary}
   └─ Session failover in Redis: 5 minutes TTL remaining
   └─ Lost frames in that 5s gap: Retransmit from OBS buffer

3. Viewer experience:
   └─ Seamless (buffering mask lost frames)
   └─ Manifest refresh detects new stream_id
   └─ Continue playback from next segment

4. Cleanup:
   └─ Mark old ingest session as "failed"
   └─ Alert on-call engineer if >10 consecutive failures
```

**Trade-offs**:
| Approach | Pros | Cons |
|----------|------|------|
| **Accept all bitrates, transcode** | Maximum streamer flexibility | Transcoding cost (GPU), variable quality |
| **Enforce max bitrate rule** | Predictable costs, consistent quality | Streamers get lag feedback (not user-friendly) |
| **Adaptive ingest (Twitch)** | Optimize for each streamer | Complex implementation, harder debugging |
| **Quality-based tier** | Simple, predictable | May reject streams unnecessarily |

**Recommendation**: **Adaptive bitrate detection with lenient limits** (support up to 10 Mbps, but recommend lower to streamer)

---

### Component 2: Transcoding Pipeline & Latency Optimization

**Challenge**: Transcode 10M concurrent streams to 3+ bitrates each in <2 seconds

**Distributed Transcoding Architecture**:
```
┌─────────────────────────────────────────────────────────┐
│          Transcoding Coordinator (Go service)            │
│  • Consume jobs from Kafka (ingest-{region})            │
│  • Route to least-loaded worker                         │
│  • Monitor worker health (heartbeat every 5s)           │
│  • Rebalance if worker dies                             │
│  • Track per-streamer quotas (fairness)                 │
└─────────────────────────────────────────────────────────┘
         │ (Spawn jobs with deadline)
    ┌────┴──────────────────────────────┐
    │   Transcoding Worker Fleet        │
    │   (100-1000 workers per region)   │
    │                                    │
    │  GPU (NVIDIA A100): 300 workers   │
    │  └─ 30 FPS @ 1080p, 2x real-time │
    │  └─ Cost: $2/hr per GPU           │
    │                                    │
    │  CPU (c5.9xlarge): 700 workers    │
    │  └─ 15 FPS @ 1080p, 1x real-time │
    │  └─ Cost: $0.30/hr per CPU        │
    │                                    │
    │  Total cost: $600K/month for      │
    │  10M concurrent streams           │
    └────┬──────────────────────────────┘
         │ (Output HLS segments)
┌────────▼──────────────────────────────┐
│      Segmentation & Muxing             │
│  • FFmpeg -i output.ts -segment_time 2 │
│  • Split into 2-second chunks          │
│  • Generate .m3u8 playlist              │
│  • Compute checksums                   │
└────────┬──────────────────────────────┘
         │ (Push to CDN)
┌────────▼──────────────────────────────┐
│      CDN Upload (Regional)             │
│  • Queue segments for edge push        │
│  • Priority: new segments first        │
│  • Retry failed uploads 3x             │
│  • Batch push (100 segments at once)   │
└────────────────────────────────────────┘
```

**Latency Breakdown**:
```
Streamer Encodes ────────────────────────► 100 ms (encoder lag)
RTMP Ingest Buffer (2s jitter buffer) ────────────────────► 2000 ms
Transcoding (1080p → 3 bitrates) ──────────────────► 800 ms (GPU)
Segmentation (.ts files) ─────────────────────────► 200 ms
Upload to CDN (regional) ────────────────────────► 300 ms (10 Mbps uplink)
Propagation to CDN edges ────────────────────────► 500 ms (geo-distributed)
Viewer downloads segment ────────────────────────► 500 ms (CDN delivery)
Viewer decodes + renders ────────────────────────► 200 ms

TOTAL: ~4.6 seconds (Twitch typical: 3-5 seconds for "fast" mode)
```

**Optimization Techniques**:

1. **Parallel Encoding**:
```
Instead of sequential: 1080p → 720p → 480p (slow)
Use parallel: 1080p, 720p, 480p simultaneously

FFmpeg command:
ffmpeg -i input.flv \
  -filter_complex "[0:v]split=3[1080p][720p][480p];\
    [1080p]scale=1920:1080[1080p_scaled];\
    [720p]scale=1280:720[720p_scaled];\
    [480p]scale=854:480[480p_scaled]" \
  -map "[1080p_scaled]" -c:v h264 -b:v 6M -y 1080p.ts \
  -map "[720p_scaled]" -c:v h264 -b:v 4.5M -y 720p.ts \
  -map "[480p_scaled]" -c:v h264 -b:v 2.5M -y 480p.ts

Speedup: 3x vs sequential
```

2. **Hardware Acceleration**:
```
CPU-only FFmpeg: 15 FPS @ 1080p (1x real-time)
GPU-accelerated: 30+ FPS @ 1080p (2x real-time)

NVIDIA GPU support:
ffmpeg -hwaccel cuda -c:v h264_cuvid -i input \
  -c:v h264_nvenc -b:v 6M output.ts

Cost vs benefit:
  GPU: $2/hr, 2x speedup (30 FPS)
  CPU: $0.30/hr, 1x speedup (15 FPS)
  Break-even: GPU pays for itself at 2M+ concurrent streams
```

3. **Segment-Based Encoding** (Early segment release):
```
Don't wait for full 10 seconds of source:
  Frame 0: Receive, start encoding for segment 0
  Frame 30: Encode 1st second, start uploading to CDN
  Frame 60: Finish segment 0, upload to CDN (latency: 1s)
  Frame 90: Segment 1 ready, upload

Latency reduced from 2000ms (full buffering) to 500ms per segment
Trade-off: Higher jitter if streamer's bitrate fluctuates
```

4. **Codec Selection by Network**:
```
If streamer uploads H.264: Transcode to H.264 (fast)
If streamer uploads VP9: Transcode to VP9 (re-encode unnecessary)
If streamer uploads HEVC: Transcode from HEVC to H.264
  (HEVC → H.264 is expensive; recommend H.264 to streamer)
```

**Trade-offs**:
| Approach | Pros | Cons |
|----------|------|------|
| **GPU acceleration** | 2x speedup, lower latency | High cost ($2/hr) |
| **CPU transcoding** | Low cost, widely available | High latency (2s+) |
| **Pass-through (no transcode)** | Instant, free | Requires streamer to encode all bitrates |
| **Segment-based early release** | Lower latency | Jitter, quality issues |
| **Twitch Hybrid** | GPU for live, CPU for VOD | Complex, mixed costs |

**Recommendation**: **GPU for live streams, CPU for VOD; segment-based encoding with 1s latency target**

---

### Component 3: Chat at Scale (500K RPS)

**Challenge**: Deliver 500K chat messages/sec to 50M viewers with <1s latency, no message loss

**Chat Architecture** (Multi-tiered):
```
┌──────────────────────────────────────────┐
│     Chat Service (Stateless, 10K nodes)  │
│                                          │
│  Per node: 50K concurrent connections   │
│  × 10K nodes = 500M connections         │
│  (Much higher than viewer base, enables │
│   redundancy)                            │
│                                          │
│  WebSocket upgrade, message validation, │
│  rate limiting (10 msgs/sec per user)   │
└──────────────────────────────────────────┘
         │ (Validated messages)
┌────────▼──────────────────────────────┐
│  Kafka Topic: chat-{channel_id}        │
│                                        │
│  Partitions: 100 per channel           │
│  (Partition by user_id % 100)          │
│  Replication: 3x                       │
│  Retention: 7 days (for chat replay)   │
│                                        │
│  Throughput: 500K messages/sec peak    │
│  = 200 messages/sec per partition avg  │
│    (well below Kafka limit of 1M/sec)  │
└────────┬──────────────────────────────┘
         │ (Fan-out to subscribers)
┌────────▼──────────────────────────────┐
│  Redis Pub/Sub (Per channel)           │
│                                        │
│  Subscription:                         │
│  All viewers join channel:xyz pub/sub  │
│  channel:xyz → 100K subscribers        │
│  (for larger channels)                 │
│                                        │
│  Message flow:                         │
│  Kafka consumer → Redis PUBLISH        │
│  Redis PUBLISH → Subscribers (fanout)  │
│                                        │
│  Latency: <100ms Redis → subscribers   │
└────────┬──────────────────────────────┘
         │ (Deliver to user)
┌────────▼──────────────────────────────┐
│   Chat Service Node (Local fanout)     │
│                                        │
│   For each connected user on node:     │
│   Send message via WebSocket           │
│   Latency: <10ms local send            │
│                                        │
│   Fallback: If node doesn't have user, │
│   message cached in Redis (MRU cache)  │
│   User can fetch missed messages       │
│   on reconnect (catch-up)              │
└────────────────────────────────────────┘
```

**Rate Limiting & Moderation**:
```python
class ChatRateLimiter:
    def __init__(self):
        self.user_message_count = {}  # {user_id: [timestamps]}

    def is_allowed(self, user_id, channel_id):
        """Check if message should be sent"""
        now = time.time()

        # 1. Rate limit: 10 messages per second (per user)
        messages = self.user_message_count.get(user_id, [])
        recent = [t for t in messages if now - t < 1]
        if len(recent) >= 10:
            return False, "Rate limit exceeded"

        # 2. Spam detection: repeated same message 3x → timeout
        if len(messages) > 0:
            last_msg = self.get_last_message(user_id)
            if last_msg == current_msg and recent_count > 2:
                return False, "Spam detected"

        # 3. Banned users in channel
        if is_banned(user_id, channel_id):
            return False, "You are banned"

        # 4. Slowmode: messages must be spaced by 5s
        if channel_has_slowmode and recent:
            return False, f"Wait {5 - (now - recent[-1]):.0f}s"

        self.user_message_count[user_id] = messages + [now]
        return True, "Allowed"

    def filter_message(self, text):
        """Moderate message content"""
        # Regex-based keyword matching (fast, no ML)
        banned_words = ['inappropriate1', 'spam_phrase', ...]
        for word in banned_words:
            if word.lower() in text.lower():
                return 'flagged'
        return 'approved'
```

**Handling High-Peak Channels** (100K+ concurrent viewers):
```
Normal channel (10K viewers):
  └─ Kafka partition → Redis Pub/Sub → users
  └─ All messages delivered

Mega channel (100K+ viewers):
  └─ Problem: Redis PUBLISH to 100K subscribers slow
  └─ Solution: SHARDED CHAT

Sharded Chat:
  Partition viewers by user_id % 10:
    Shard 0: users 0-9,999 (subscribe to channel:xyz:shard:0)
    Shard 1: users 10000-19999 (subscribe to channel:xyz:shard:1)
    ...
    Shard 9: users 90000-99999 (subscribe to channel:xyz:shard:9)

  Message distribution:
    Kafka consumer partitions by user_id
    Each Kafka partition has corresponding Redis shard
    Reduces Redis subscribers per pub/sub from 100K to 10K
    Linear scaling with viewer count
```

**Chat Persistence & Replay**:
```json
DynamoDB Chat Message:
{
  "channel_id": "channel:67890",
  "timestamp": "2024-03-15T10:05:30.123Z",
  "message_id": "msg:uuid",
  "user_id": "user:12345",
  "text": "Great stream!",
  "moderation_status": "approved",
  "ttl": 604800  # Auto-delete after 7 days
}

Viewer gets last 100 messages on join:
GET /api/v1/chat/{channel_id}/messages?limit=100
Sorted by timestamp DESC

Catch-up after reconnect:
GET /api/v1/chat/{channel_id}/messages?since=timestamp
Returns all messages newer than provided timestamp
```

**Trade-offs**:
| Design | Pros | Cons |
|--------|------|------|
| **Kafka only** | Durable, replay available | Latency (100ms+), complex consumer mgmt |
| **Redis Pub/Sub only** | <50ms latency, simple | No persistence, no replay on disconnect |
| **Kafka + Redis (Twitch)** | Low latency + durable | Dual infrastructure, operational cost |
| **Sharded Pub/Sub** | Scales to mega-channels | Complex partition logic, rebalancing |
| **Direct WebSocket fanout** | Lowest latency | Doesn't scale, single point of failure |

**Recommendation**: **Kafka for durability + Redis Pub/Sub for low-latency fanout, sharded for 100K+ viewers**

---

## 7. Scalability & Performance

### Scaling Per Layer

#### Ingest Layer
- **RTMP Servers**: 10K concurrent per server
- **Needed**: 10M streams / 10K = 1000 servers
- **Regional distribution**: 200 per region × 5 regions (US, EU, APAC, India, Brazil)
- **Cost**: 1000 × c5.2xlarge × $0.34/hr = ~$250K/month

#### Transcoding Layer
- **GPU nodes**: 30 streams per GPU (1x real-time encoding)
- **Needed**: 10M / 30 = 333K GPUs
- **Hybrid approach**: 300K CPU nodes + 30K GPU nodes
- **Cost**: 300K × c5.9xlarge ($1/hr) + 30K × A100 GPU ($2/hr) = $360K + $60K = $420K/month

#### CDN Layer
- **Cache size per edge node**: 225 TB (full library)
- **Number of edges**: ~1000 globally
- **Cost**: Akamai ~$10-20 per Gbps/month → $1.5B-3B/month for 150 Tbps egress

#### Chat Layer
- **WebSocket servers**: 500K RPS / 50K RPS per server = 10K servers
- **Cost**: 10K × c5.xlarge ($0.17/hr) = ~$15K/month
- **Kafka**: 100 brokers, 100 partitions per channel = 10K partitions
- **Redis**: 10 TB (message cache, sessions)

### Sharding Strategy

**Chat Message Sharding** (by channel_id):
```
Kafka Topic: chat
Partitions: 10,000 (100 partitions per 100 channels on average)
Topic partitioning scheme:
  channel_id hash % 10000 = partition

Advantages:
  - All messages for same channel in same partition
  - Ordering guarantee within channel
  - Scalable: add partitions when needed
  - Consumer group rebalance: <5 seconds

Rebalancing:
  - Add new partition: partition 10000
  - Reassign older partitions to new consumer
  - Old consumers drop, new consumer takes over
```

**Stream Metadata Sharding** (PostgreSQL by channel_id):
```
Primary DB: pg-primary.twitch.internal
Read Replicas: pg-replica-1 through pg-replica-10

Routing logic:
if hash(channel_id) % 100 < 5:
    SELECT from pg-replica-1.twitch.internal
elif hash(channel_id) % 100 < 10:
    SELECT from pg-replica-2.twitch.internal
...

Write traffic:
- All writes to primary (synchronous replication)
- Reads from replicas (10x read scaling)
```

### Performance Optimizations

1. **Proactive CDN Push** (not reactive pull):
   - Transcoding service pushes segments immediately
   - Edge cache expires after 24 hours
   - Eliminates cache miss latency

2. **Gzip Compression**:
   - Compress JSON responses (manifest, metadata) 60%
   - Compress chat messages 40%

3. **Connection Multiplexing**:
   - Use HTTP/2 for manifest + chat API requests
   - Single connection for multiple requests

4. **Viewer Batching**:
   - Instead of sending chat messages individually, batch in 100ms windows
   - Reduce packet overhead, allow for ACK batching

5. **Database Query Optimization**:
   - Cache stream metadata in Redis (TTL: 5 min)
   - Pre-compute trending channels (refresh hourly)
   - Index by status (live streams only)

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios

| Failure | Impact | Detection | Mitigation |
|---------|--------|-----------|-----------|
| **Ingest server dies** | 10K streams lose connection | Health check, RTMP timeout | Streamer auto-reconnects to backup ingest |
| **Transcoding worker crash** | 30 streams wait for output | Health check heartbeat | Coordinator reassigns jobs to other workers |
| **CDN edge cache fails** | Origin overloaded with requests | Request latency spikes | Auto-reroute to secondary edge |
| **Kafka broker fails** | Rebalance cluster (30s) | Broker heartbeat | 3x replication ensures no loss |
| **Redis pub/sub down** | Chat messages buffer in Kafka | Redis connection timeout | Fall back to direct WebSocket fanout |
| **Chat service node fails** | 50K connected users disconnect | WebSocket timeout | Client auto-reconnects to another node |
| **Database primary fails** | No writes for 30 seconds | Replication lag spike | Automatic failover to standby |
| **Region entire outage** | 50M concurrent viewers loss | All services down | Failover to secondary region (5-min RTO) |

### Durability & Availability

**Replication**:
- **Kafka**: Replication factor 3 (min in-sync: 2)
- **PostgreSQL**: Synchronous replication to standby
- **DynamoDB**: 3x automatic within region
- **Redis**: Async replication across 3 nodes
- **S3**: Multi-region replication (15-min RTO)

**Backup Strategy**:
- Daily snapshots: Kafka (for replay), PostgreSQL (for recovery)
- Continuous streaming: DynamoDB → S3
- RTO: 5 minutes for any service
- RPO: 1 minute for DynamoDB, 0 for PostgreSQL

**Circuit Breaker** (for transcoding service):
```python
class TranscodingCircuitBreaker:
    def __init__(self, max_failures=10, timeout=60):
        self.consecutive_failures = 0
        self.max_failures = max_failures
        self.timeout = timeout
        self.state = "CLOSED"
        self.last_failure_time = None

    def submit_job(self, stream_id, job_config):
        if self.state == "OPEN":
            if time.time() - self.last_failure_time > self.timeout:
                self.state = "HALF_OPEN"
            else:
                # Circuit open, drop low-priority jobs
                if job_config['priority'] < 'high':
                    return None
                else:
                    # Queue job for retry
                    return queue_retry(stream_id, job_config)

        try:
            worker = coordinator.find_least_loaded_worker()
            worker.submit(job_config)
            self.consecutive_failures = 0
            self.state = "CLOSED"
        except Exception:
            self.consecutive_failures += 1
            self.last_failure_time = time.time()
            if self.consecutive_failures >= self.max_failures:
                self.state = "OPEN"
                alert_on_call("Transcoding service degraded")
```

---

## 9. Monitoring & Observability

### Key Metrics

| Metric | Target | Collection |
|--------|--------|-----------|
| **Streaming** | | |
| Stream Start Latency | <3s | Client SDK |
| Rebuffering Rate | <1% | Client event tracking |
| Avg Bitrate | 3-5 Mbps | Server-side metrics |
| Concurrent Viewers | Monitor | Viewer count aggregation |
| **Ingest** | | |
| Ingest Latency | <2s | Ingest server metrics |
| RTMP Connection Success | >99.5% | Connection logs |
| Dropped Frames | <1% | Encoder reporting |
| Bitrate Adaptation | Monitor | Ingest bitrate histogram |
| **Transcoding** | | |
| Job Completion Time | <5s | Job queue metrics |
| Worker CPU Usage | 40-70% | Prometheus |
| Queue Depth | <1M jobs | Job queue length |
| GPU Utilization | >80% | NVIDIA metrics |
| **Chat** | | |
| Message Latency | <1s | Timestamp differential |
| Chat Message Loss | 0% | Kafka lag monitoring |
| Server Message Throughput | 500K RPS | RPS histogram |
| **Quality** | | |
| Video Quality Score | >8.0/10 | ML-based assessment |
| Audio Quality | >90 dB SNR | Audio quality metrics |
| Resolution Distribution | Monitor | Histogram by bitrate |

### Logging & Tracing

**Stream Quality Telemetry**:
```json
{
  "stream_id": "stream:uuid",
  "channel_id": "channel:67890",
  "user_id": "user:12345",
  "timestamp": "2024-03-15T10:00:00Z",
  "ingest_bitrate_kbps": 5200,
  "ingest_fps": 59.9,
  "ingest_resolution": "1920x1080",
  "encoder": "obs-studio",
  "dropped_frames": 0,
  "total_frames_sent": 50000,
  "transcoding_latency_ms": 800,
  "segment_count": 300,
  "avg_segment_creation_latency_ms": 250,
  "cdn_cache_hit_ratio": 0.98,
  "concurrent_viewers": 15000,
  "viewer_bitrates": {
    "1080p60": "15%",
    "720p60": "35%",
    "480p30": "45%",
    "360p30": "5%"
  },
  "rebuffering_events": 2,
  "avg_rebuffer_duration_ms": 1500,
  "viewership_duration_minutes": 120
}
```

**Alerting Rules**:
```yaml
groups:
  - name: ingest_quality
    rules:
      - alert: HighDroppedFrames
        expr: dropped_frames_percent > 5
        for: 1m
        annotations:
          summary: "Stream {{ $stream_id }} dropping {{ $value }}% frames"

      - alert: TranscodingBacklog
        expr: transcoding_queue_depth > 1000000
        for: 5m
        annotations:
          summary: "Transcoding queue backlog {{ $value }} jobs"
```

---

## 10. Trade-offs & Alternatives

### Decision Table

| Decision | Chosen | Alternatives | Reason |
|----------|--------|--------------|--------|
| **Ingest Protocol** | RTMPS | SRT, RTSP, WebRTC | RTMPS: widely supported by OBS, low latency |
| **Streaming Protocol** | HLS (HTTP) | RTMP, DASH, LL-HLS | HLS: adaptive bitrate, CDN-friendly, standard |
| **Transcoding Hardware** | Hybrid GPU/CPU | GPU-only, ASIC, CPU-only | Hybrid balances cost + performance |
| **Chat Transport** | WebSocket + Kafka | HTTP polling, gRPC, MQTT | WebSocket: low latency, server push native |
| **Video Codec** | H.264 primary, VP9 fallback | AV1, HEVC | H.264: universal support, efficient, mature |
| **Storage for VOD** | S3 hot + Glacier cold | All hot, all cold, proprietary | Tiered reduces cost 90% after 7 days |
| **Metadata DB** | PostgreSQL | MongoDB, Cassandra | PostgreSQL: ACID, strong consistency |
| **Chat Durability** | DynamoDB + Kafka | Kafka-only, DynamoDB-only | Dual ensures both latency + durability |
| **CDN Strategy** | Akamai + CloudFront | Akamai-only, self-owned | Multi-CDN for redundancy + cost negotiation |
| **Moderation** | Regex + keyword filtering | ML-based, manual review | Regex: fast, deterministic; ML: future |

### Trade-off Analysis

#### Ingest Latency vs Quality Consistency
```
Low Latency (1s buffer):
  ✓ Stream-to-viewer latency: 3-4s total
  ✗ Jitter buffer tiny, quality degraded on packet loss
  ✗ Encoder must maintain <1s buffer (hard requirement)

High Buffering (5s buffer):
  ✓ Smooth quality, tolerates 10% packet loss
  ✗ Stream-to-viewer latency: 8-10s total (feels "delayed")
  ✗ Not suitable for interactive streaming (Twitch chat lags)

Twitch's Choice: 2s BUFFER (compromise)
  - Tolerate 3-5% packet loss gracefully
  - Maintain 4-5s E2E latency (acceptable for live)
  - Streamer feedback on buffer health in OBS
```

#### Transcoding Cost vs Quality
```
Pre-computed all formats:
  ✓ Instant adaptation to viewer needs
  ✗ 3-4x storage (cost: $100K+/month)
  ✗ Inflexible for new codecs (AV1 adoption)

On-demand transcoding:
  ✓ Minimal storage
  ✗ 2-3 second latency (not suitable for live)
  ✗ Unpredictable cost spikes during peaks

Twitch Hybrid: Pre-compute 3 main bitrates
  - 480p, 720p, 1080p pre-transcoded
  - Everything else on-demand (2nd+ transcoding pass)
  - Storage cost: 2x baseline (reasonable)
  - Quality: 98% of users served from pre-computed
```

#### Chat Scale: Sharding vs Broadcast
```
Single Kafka partition (no sharding):
  ✓ Simple, easy to reason about
  ✗ Max 1M messages/sec per partition limit
  ✗ Mega-channels (100K viewers) hit limit early

Sharded by channel:
  ✓ Scales linearly with channels
  ✗ Cross-channel queries harder
  ✗ Rebalancing complexity

Twitch's Approach: Shard by channel_id, split mega-channels
  - Normal channels: 1 partition
  - 100K+ viewers: 100 partitions (shard by user_id)
  - Transparent to application layer
```

---

## 11. Summary

Twitch is a live streaming platform serving 50M concurrent viewers and 10M concurrent streamers globally. The architecture uses RTMPS ingest to accept variable-quality streams, followed by regional transcoding into 3+ standard bitrates (480p, 720p, 1080p) to normalize quality. Transcoded HLS segments are proactively pushed to a global CDN (Akamai), enabling <3-second end-to-end latency from encoder to viewer. Chat handles 500K messages/second using a hybrid Kafka + Redis Pub/Sub architecture, sharded by channel for mega-channels with 100K+ concurrent viewers. DynamoDB stores persistent chat history with 7-day retention; PostgreSQL maintains stream metadata with read replicas for horizontal read scaling. Ingest failover is handled via backup RTMP URLs, and transcoding auto-scales using GPU + CPU worker fleets with circuit breakers for graceful degradation. Reliability is achieved through multi-region replication and automated failover with <5-minute RTO.

---

## 12. References

1. **RTMPS Protocol**: [RFC 2246 (TLS) + RTMP Spec](https://en.wikipedia.org/wiki/Real_Time_Messaging_Protocol) — Real-time video ingestion
2. **HLS Standard**: [RFC 8216 - HTTP Live Streaming](https://tools.ietf.org/html/rfc8216) — Adaptive bitrate streaming protocol
3. **Kafka Scalability**: [Kafka At Scale](https://kafka.apache.org/) — Distributed streaming at 1M msgs/sec
4. **FFmpeg Transcoding**: [FFmpeg Hardware Acceleration](https://trac.ffmpeg.org/wiki/HWAccelIntro) — GPU/CPU encoding trade-offs
5. **CDN Architecture**: [Akamai Content Delivery](https://www.akamai.com/) — Edge node caching, DDoS mitigation
6. **Distributed Systems**: [Designing Data-Intensive Applications](https://dataintensive.fund/) — Scalability patterns, replication
7. **Twitch Tech Blog**: [Twitch Architecture](https://blog.twitch.tv/) — Platform engineering insights
8. **Real-time Analytics**: [ClickHouse Documentation](https://clickhouse.com/) — Time-series analytics at scale
