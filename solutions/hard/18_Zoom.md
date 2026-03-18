# System Design: Zoom / Video Conferencing Platform

## 1. Requirements Clarification

### Functional Requirements
- Support 1:1 calls, group meetings (up to 1000 participants per meeting)
- Real-time audio and video transmission with low latency (<150ms)
- Screen sharing with high fidelity (dynamic resolution, 15-60 FPS)
- Recording and playback (local and cloud storage)
- Chat (text messages, file sharing during meeting)
- Meeting controls (mute, unmute, remove participants, lock meeting)
- Virtual backgrounds and filters
- Breakout rooms for group collaboration
- Meeting scheduling and calendar integration
- Waiting room and participant management

### Non-Functional Requirements
- **Scale**: 300M+ users, 50M concurrent meeting participants, 10M simultaneous meetings during peak
- **Latency**: <150ms end-to-end audio/video delay (E2E)
- **Availability**: 99.95% uptime (three 9s)
- **Video Quality**: Adaptive quality (360p to 4K) with variable bandwidth
- **Audio Quality**: HD audio (16 kHz minimum, 48 kHz preferred)
- **Security**: End-to-end encryption (optional), AES-256 for transport, TLS 1.3
- **Network Efficiency**: Optimize for users on 2G/LTE with <500 Kbps bandwidth
- **Multi-platform**: Web, iOS, Android, Windows, macOS, Linux

### Out of Scope
- Live streaming to external audiences (focus on conferencing only)
- Advanced video editing during recordings
- Dolby Atmos spatial audio
- AI-powered transcription and translation (advanced features)

---

## 2. Back-of-the-Envelope Estimation

### Scale
- **DAU**: 100M daily active users
- **Peak Concurrent Meetings**: 10M simultaneous meetings
- **Avg Participants per Meeting**: 5 (ranges 1-1000)
- **Peak Concurrent Participants**: 50M
- **RPS (Signaling)**:
  - Meeting join/leave: ~100K RPS (10M meetings × 1 join/leave per 100 sec)
  - ICE candidate exchange: ~500K RPS (50M participants × 10 candidates each during setup)
  - Chat messages: ~200K RPS (50M participants × messages/min)

### Bandwidth
- **Per Participant Ingress**:
  - Video 1080p: ~2.5 Mbps
  - Audio: 128 Kbps
  - Total: ~2.6 Mbps per stream
- **Peak Ingress Bandwidth**: 50M participants × 2.6 Mbps = 130 Tbps
- **Egress Bandwidth** (depends on architecture):
  - MCU (Multipoint Control Unit): 50M × 2.6 Mbps = 130 Tbps (server-side heavy)
  - SFU (Selective Forwarding Unit): 50M × 2.6 Mbps × avg 5 = 650 Tbps (more efficient)

### Storage
- **Recording Storage**: 10M meetings/day × 5 participants × 2.6 Mbps × 1 hour avg = 180 PB/day
  - Retention: 30 days → 5.4 EB (archive to cold storage after 7 days)
- **Message History**: 100M users × 100 messages × 1 KB = 10 TB
- **Meeting Metadata**: 100M meetings × 10 KB = 1 TB

### Compute
- **SFU Servers**: 50M concurrent participants / 1000 per SFU = 50K SFU instances
  - Each SFU: 16-core, 64 GB RAM, 1 Gbps NIC
  - Cost: ~$50K/month per SFU × 50K = $2.5B/month (unrealistic, shows need for optimization)
- **Signaling Servers**: 100K RPS / 10K RPS per server = 10 signaling servers per region

---

## 3. API Design

### Signaling API

**Initiate Meeting** (via HTTPS/WebSocket):
```
POST /api/v1/meetings
Request:
{
  "user_id": "user:12345",
  "meeting_topic": "Team Standup",
  "duration_minutes": 60,
  "password_required": false,
  "waiting_room_enabled": true,
  "allow_screen_sharing": true,
  "enable_recording": false,
  "participant_limit": 100
}

Response:
{
  "meeting_id": "meeting:uuid",
  "join_url": "https://zoom.us/j/123456789",
  "created_at": "2024-03-15T10:00:00Z",
  "signaling_server": "signal-us-west-1.zoom.internal",
  "signaling_port": 5222,  # TURN server port
  "ice_servers": [
    {
      "urls": "stun:stun.l.google.com:19302",
      "type": "STUN"
    },
    {
      "urls": "turn:turn.zoom.internal:3478",
      "username": "user:12345",
      "credential": "base64-token",
      "credentialType": "password"
    }
  ]
}
```

**Join Meeting** (WebSocket):
```
ws://signal-us-west-1.zoom.internal:5222

Message: JOIN_MEETING
{
  "type": "JOIN_MEETING",
  "meeting_id": "meeting:uuid",
  "participant_id": "participant:uuid",
  "user_id": "user:12345",
  "device_info": {
    "os": "Windows 10",
    "client_version": "5.15.0",
    "capabilities": {
      "max_resolution": "1080p",
      "supports_h264": true,
      "supports_vp9": true,
      "supports_screen_share": true
    }
  }
}

Response: MEETING_JOINED or WAITING_ROOM
{
  "type": "MEETING_JOINED",
  "meeting_id": "meeting:uuid",
  "participant_id": "participant:uuid",
  "other_participants": [
    {
      "participant_id": "participant:2",
      "user_id": "user:456",
      "audio_enabled": true,
      "video_enabled": true,
      "screen_sharing": false
    }
  ],
  "media_server": "media-us-west-1-003.zoom.internal",
  "media_port": 5000
}
```

**ICE Candidate Exchange**:
```
Message: ICE_CANDIDATE
{
  "type": "ICE_CANDIDATE",
  "meeting_id": "meeting:uuid",
  "from_participant": "participant:1",
  "to_participant": "participant:2",
  "candidate": {
    "candidate": "candidate:123 1 UDP 2113937151 192.168.1.1 54321 typ host",
    "sdpMLineIndex": 0,
    "sdpMid": "0"
  }
}
```

**Offer/Answer Exchange**:
```
Message: SDP_OFFER
{
  "type": "SDP_OFFER",
  "meeting_id": "meeting:uuid",
  "from_participant": "participant:1",
  "to_participant": "participant:2",
  "sdp": "v=0\no=user1 123 456 IN IP4 192.168.1.1\ns=Zoom Meeting\n..."
}

Message: SDP_ANSWER
{
  "type": "SDP_ANSWER",
  "meeting_id": "meeting:uuid",
  "from_participant": "participant:2",
  "to_participant": "participant:1",
  "sdp": "v=0\no=user2 789 012 IN IP4 192.168.1.2\ns=Zoom Meeting\n..."
}
```

### REST API for Management

```
GET /api/v1/meetings/{meeting_id}
Response: {meeting details}

PUT /api/v1/meetings/{meeting_id}/participants/{participant_id}/mute
Request: {"action": "mute"}

DELETE /api/v1/meetings/{meeting_id}/participants/{participant_id}
(Remove participant from meeting)

POST /api/v1/recordings
Request: {meeting_id, format: "mp4"}
Response: {recording_id, storage_location}

GET /api/v1/chat/{meeting_id}/messages?limit=50
Response: {messages: [{text, user_id, timestamp}, ...]}

POST /api/v1/meetings/{meeting_id}/chat
Request: {text: "Hello"}
Response: {message_id, timestamp}
```

---

## 4. Data Model / Schema Design

### Database Choice
- **Signaling Metadata**: **PostgreSQL** with read replicas (meeting state, participants)
- **User Sessions**: **DynamoDB** or **Redis** (real-time, fast TTL-based cleanup)
- **Recording Metadata**: **DynamoDB** (meeting_id, recording_id, timestamps)
- **Chat Messages**: **DynamoDB Streams** + **Elasticsearch** (queryable, persistent)
- **Analytics**: **ClickHouse** (time-series, columnar storage)

### Entity Schemas

**Meetings Table (PostgreSQL)**
```sql
CREATE TABLE meetings (
  meeting_id UUID PRIMARY KEY,
  organizer_id VARCHAR(50) NOT NULL,
  topic VARCHAR(255),
  meeting_type ENUM('one_on_one', 'group', 'webinar'),
  status ENUM('scheduled', 'in_progress', 'ended'),
  start_time TIMESTAMP,
  end_time TIMESTAMP,
  duration_minutes INT,
  password VARCHAR(10),
  waiting_room_enabled BOOLEAN DEFAULT false,
  recording_enabled BOOLEAN DEFAULT false,
  max_participants INT DEFAULT 1000,
  created_at TIMESTAMP,
  updated_at TIMESTAMP
);

CREATE INDEX idx_meetings_organizer_start ON meetings(organizer_id, start_time DESC);
CREATE INDEX idx_meetings_status ON meetings(status);
```

**Participants Table (PostgreSQL)**
```sql
CREATE TABLE participants (
  participant_id UUID PRIMARY KEY,
  meeting_id UUID REFERENCES meetings(meeting_id),
  user_id VARCHAR(50),
  join_time TIMESTAMP,
  leave_time TIMESTAMP,
  audio_enabled BOOLEAN DEFAULT true,
  video_enabled BOOLEAN DEFAULT false,
  screen_sharing BOOLEAN DEFAULT false,
  is_host BOOLEAN DEFAULT false,
  network_quality ENUM('excellent', 'good', 'fair', 'poor'),
  updated_at TIMESTAMP,
  UNIQUE(meeting_id, user_id, join_time)
);

CREATE INDEX idx_participants_meeting ON participants(meeting_id);
CREATE INDEX idx_participants_user ON participants(user_id);
```

**Sessions Table (Redis/DynamoDB, for active meetings)**
```
Key: session:{meeting_id}:{participant_id}
TTL: 30 minutes (auto-cleanup if client disconnects)

{
  "participant_id": "participant:uuid",
  "user_id": "user:12345",
  "meeting_id": "meeting:uuid",
  "peer_id": "peer:uuid",  # WebRTC peer connection ID
  "signaling_server": "signal-us-west-1.zoom.internal",
  "media_server": "media-us-west-1-003.zoom.internal",
  "join_time": 1710498000,
  "last_heartbeat": 1710498120,
  "video_bitrate": 2500,  # Kbps
  "audio_bitrate": 128,
  "packet_loss": 0.02,  # 2%
  "rtt_ms": 45,  # Round-trip time
  "jitter_ms": 12,
  "audio_enabled": true,
  "video_enabled": true,
  "screen_sharing": false
}
```

**Chat Messages Table (DynamoDB + Elasticsearch)**
```
DynamoDB Schema:
PK: meeting_id
SK: timestamp#message_id

{
  "meeting_id": "meeting:uuid",
  "timestamp": "2024-03-15T10:30:45Z",
  "message_id": "msg:uuid",
  "user_id": "user:12345",
  "text": "Hello everyone!",
  "message_type": "text",  # "text", "file", "mention"
  "file_url": null,
  "mentioned_users": [],
  "edited_at": null,
  "deleted": false,
  "ttl": 2592000  # 30 days (DynamoDB auto-delete)
}

Elasticsearch Index:
{
  "meeting_id": "meeting:uuid",
  "timestamp": "2024-03-15T10:30:45Z",
  "user_id": "user:12345",
  "text": "Hello everyone!"
}
```

**Recordings Table (DynamoDB)**
```
PK: recording_id
SK: meeting_id

{
  "recording_id": "recording:uuid",
  "meeting_id": "meeting:uuid",
  "organizer_id": "user:12345",
  "start_time": "2024-03-15T10:00:00Z",
  "end_time": "2024-03-15T11:00:00Z",
  "duration_seconds": 3600,
  "file_size_bytes": 2147483648,  # 2 GB
  "status": "completed",  # "processing", "completed", "failed"
  "storage_location": "s3://zoom-recordings/recording:uuid/video.mp4",
  "thumbnail_url": "s3://zoom-recordings/recording:uuid/thumbnail.jpg",
  "created_at": "2024-03-15T11:05:00Z",
  "retention_days": 30,
  "deleted_at": null
}
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌─────────────────────────────────────────────────────────────────┐
│                     Client Layer                                 │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐            │
│  │ Web (WASM)   │  │ iOS (Swift)  │  │ Android      │            │
│  │ Opus codec   │  │ WebRTC lib   │  │ (Kotlin)     │            │
│  └──────────────┘  └──────────────┘  └──────────────┘            │
└────────────────────┬─────────────────────────────────────────────┘
                     │ (WebRTC over UDP/TCP, Signaling over WSS)
         ┌───────────┼───────────┐
         │           │           │
    ┌────▼─────┐ ┌──▼──────┐ ┌──▼──────────┐
    │ STUN      │ │ TURN     │ │ Signaling   │
    │ Server    │ │ Server   │ │ Server      │
    │(Free nat  │ │(NAT      │ │(Meet/Leave) │
    │ Traversal)│ │Traversal)│ │(SDP, ICE)   │
    └──────────┘ └──────────┘ └──────────────┘
         │
    ┌────▼──────────────────────────────────┐
    │    Media Layer (Regional)              │
    │                                        │
    │  ┌────────────────────────────────┐   │
    │  │ SFU (Selective Forwarding)      │   │
    │  │ • Receive N streams             │   │
    │  │ • Forward to M participants     │   │
    │  │ • Adaptive bitrate control      │   │
    │  │ • ~1000 participants per SFU    │   │
    │  │ • State: participant bitrates,  │   │
    │  │   resolution, codec             │   │
    │  └────────────────────────────────┘   │
    │                                        │
    │  ┌────────────────────────────────┐   │
    │  │ Recording Service               │   │
    │  │ • Receive composite stream      │   │
    │  │ • Mux audio + video             │   │
    │  │ • Write to S3 in chunks         │   │
    │  │ • Generate thumbnail            │   │
    │  └────────────────────────────────┘   │
    │                                        │
    │  ┌────────────────────────────────┐   │
    │  │ Screen Share Processor          │   │
    │  │ • Receive high-res screen stream│   │
    │  │ • Transcoding for bandwidth     │   │
    │  │ • Low-latency priority          │   │
    │  └────────────────────────────────┘   │
    └────┬──────────────────────────────────┘
         │
    ┌────▼──────────────────────────────┐
    │      Signaling/Control Layer       │
    │                                    │
    │  ┌─────────────────────────────┐  │
    │  │ Signaling Service           │  │
    │  │ (WebSocket, HTTPS)          │  │
    │  │ • User join/leave           │  │
    │  │ • Meeting state mgmt        │  │
    │  │ • Participant list sync     │  │
    │  │ • Mute/unmute commands      │  │
    │  └─────────────────────────────┘  │
    │                                    │
    │  ┌─────────────────────────────┐  │
    │  │ Chat Service                │  │
    │  │ • Message routing           │  │
    │  │ • Store in DynamoDB         │  │
    │  │ • Index for search          │  │
    │  └─────────────────────────────┘  │
    │                                    │
    │  ┌─────────────────────────────┐  │
    │  │ Meeting Management          │  │
    │  │ • Schedule, list, delete    │  │
    │  │ • Waiting room logic        │  │
    │  │ • Lock meeting              │  │
    │  └─────────────────────────────┘  │
    └────┬──────────────────────────────┘
         │
    ┌────▼──────────────────────────────┐
    │       Data Layer (Global)          │
    │                                    │
    │  ┌──────────────┐  ┌────────────┐  │
    │  │PostgreSQL    │  │DynamoDB    │  │
    │  │(Meetings,    │  │(Sessions,  │  │
    │  │ Participants)│  │ Chat, Rec) │  │
    │  └──────────────┘  └────────────┘  │
    │                                    │
    │  ┌──────────────┐  ┌────────────┐  │
    │  │Redis         │  │Elasticsearch
    │  │(Active       │  │(Chat full- │  │
    │  │ Sessions)    │  │ text search)   │
    │  └──────────────┘  └────────────┘  │
    │                                    │
    │  ┌──────────────┐  ┌────────────┐  │
    │  │S3            │  │ClickHouse  │  │
    │  │(Recordings)  │  │(Analytics) │  │
    │  └──────────────┘  └────────────┘  │
    └────────────────────────────────────┘
```

### Component Table

| Component | Technology | Role | Scaling |
|-----------|------------|------|---------|
| **Client SDK** | WebRTC + Opus/VP9 | Audio/video capture, encoding, P2P negotiation | ~1 billion instances |
| **STUN Server** | STUN (RFC 5389) | NAT binding discovery (stateless) | 10K RPS per server |
| **TURN Server** | TURN (RFC 5766) | NAT traversal relay (stateful) | 5K concurrent per server |
| **Signaling** | WebSocket + HTTPS | SDP/ICE exchange, meeting state | 10K connections per instance |
| **SFU** | Selective Forwarding (Go/Rust) | Forward streams, ABR control | 1000 participants per server |
| **Recording** | FFmpeg + S3 | Mux and store meetings | 100 concurrent per server |
| **Chat** | DynamoDB + Elasticsearch | Message storage and search | DynamoDB auto-scales |
| **Meeting DB** | PostgreSQL | Meeting metadata, scheduling | 10K connections per replica |
| **Session Cache** | Redis | Active participant state | 100K sessions per GB |
| **Transcoding** | GPU or CPU-based | Adapt screen share resolution | As needed for SFU |

### Core Workflow

#### User Joins Meeting → Receives Stream from Other Participants

```mermaid
sequenceDiagram
    participant User1 as User A
    participant Client as Client SDK
    participant Sig as Signaling Service
    participant SFU as SFU<br/>(Media Server)
    participant User2 as User B<br/>(Already in meeting)

    User1->>Client: Join meeting (meeting_id)
    Client->>Sig: WSS: JOIN_MEETING
    Sig->>Sig: Authenticate user, check waiting room
    Sig->>Sig: Fetch active participants for meeting
    Sig-->>Client: MEETING_JOINED + participant list

    Client->>Client: Create WebRTC PeerConnection
    Client->>Client: Generate ICE candidates locally
    Client->>Sig: ICE_CANDIDATE (host + reflexive)

    Client->>Sig: SDP_OFFER (video, audio, screen share)
    Sig->>SFU: New participant offer
    SFU->>SFU: Create peer connection for User A
    SFU-->>Sig: SDP_ANSWER

    Sig-->>Client: SDP_ANSWER
    Client->>Client: Add answer, establish connection

    Client->>SFU: ICE_CANDIDATE (multiple via signaling)
    SFU->>SFU: Gather candidates, attempt connection

    Note over Client, SFU: DTLS handshake completes (encryption established)

    SFU->>SFU: WebRTC connection confirmed
    Sig->>User2: PARTICIPANT_JOINED (User A is here)
    User2 Client->>User2 Client: Update UI with User A

    SFU->>SFU: Select User B's highest quality for User A<br/>(based on bandwidth estimate)
    SFU->>Client: Audio stream (User B)
    SFU->>Client: Video stream (User B, 1080p @ 5 Mbps)

    Client->>SFU: ACK receipt
    SFU->>User2: Packet loss < 2%, RTT 45ms

    Client->>Client: Decode audio/video, render
    Client->>Client: Measure own uplink (2.5 Mbps available)
    Client->>SFU: BITRATE_UPDATE (can send 2.5 Mbps video)

    SFU->>SFU: Encode User A's stream to 2.5 Mbps
    SFU->>User2: Forward User A's video (2.5 Mbps)

    User1->>Client: Enable screen sharing
    Client->>SFU: New screen share track
    SFU->>User2: Screen share stream (1920x1080 @ 30 fps)
    User2 Client->>User2 Client: Display screen share

    User1->>Client: Disable camera
    Client->>SFU: Video track disabled
    SFU->>User2: VIDEO_DISABLED (User A)
    User2 Client->>User2 Client: Show camera off indicator
```

#### Step-by-Step Text Flow
1. **Authentication & Waiting Room**: Client authenticates with Signaling Service; if waiting room enabled, host must approve
2. **Participant Discovery**: Signaling Service queries PostgreSQL for active participants in meeting
3. **WebRTC Connection Setup**: Client creates PeerConnection, gathers ICE candidates (STUN/TURN)
4. **SDP Exchange**: Client sends offer with supported codecs (Opus for audio, VP9/H.264 for video)
5. **SFU Peer Connection**: SFU creates its own PeerConnection to receive client's stream
6. **Adaptive Bitrate**: SFU measures available bandwidth, tells client max bitrate
7. **Stream Distribution**: SFU forwards User B's stream to User A at optimal bitrate
8. **Bandwidth Estimation**: Client monitors packet loss, RTT, jitter; adjusts encoder bitrate
9. **Screen Share**: Client captures screen at high resolution; SFU transcodes for other participants
10. **Session State**: Redis stores participant state (bitrate, resolution); auto-cleanup on disconnect

---

## 6. Deep Dive: Critical Components

### Component 1: SFU (Selective Forwarding Unit) Architecture

**Challenge**: Forward high-resolution video from 50M concurrent participants to different receivers with heterogeneous bandwidth

**SFU Design**:
```
┌─────────────────────────────────────────────────┐
│         SFU Instance (per meeting region)        │
│  Handles ~1000 concurrent participants max      │
│                                                  │
│  ┌────────────────────────────────────────────┐ │
│  │ Ingress Thread Pool (4 threads)             │ │
│  │ • Receive RTP packets from participants     │ │
│  │ • Decrypt SRTP (Secure RTP)                │ │
│  │ • Decode payload (H.264/VP9 metadata)      │ │
│  │ • Check sequence numbers, jitter buffer    │ │
│  └────────────────────────────────────────────┘ │
│                  │                              │
│  ┌────────────────────────────────────────────┐ │
│  │ Bandwidth Estimator (REMB feedback)         │ │
│  │ • Measure packet loss, arrival time        │ │
│  │ • Estimate available bandwidth             │ │
│  │ • Send RTCP feedback to sender              │ │
│  │ • Bitrate request: "Send 2.5 Mbps"         │ │
│  └────────────────────────────────────────────┘ │
│                  │                              │
│  ┌────────────────────────────────────────────┐ │
│  │ Transcoding Engine (CPU/GPU)                │ │
│  │ • Decode video frame (software decoder)    │ │
│  │ • Scale to different resolutions            │ │
│  │ • Re-encode for output bitrates             │ │
│  │ • Cache for reuse across receivers          │ │
│  │ (Optional: skip if same format needed)      │ │
│  └────────────────────────────────────────────┘ │
│                  │                              │
│  ┌────────────────────────────────────────────┐ │
│  │ RTP Rewriter (Simulcast handling)           │ │
│  │ • Rewrite SSRC (Synchronization Source)     │ │
│  │ • Adjust sequence numbers                   │ │
│  │ • Update timestamps for each receiver       │ │
│  └────────────────────────────────────────────┘ │
│                  │                              │
│  ┌────────────────────────────────────────────┐ │
│  │ Egress Thread Pool (4 threads)              │ │
│  │ • Forward RTP packets to subscribers        │ │
│  │ • Encrypt SRTP                              │ │
│  │ • Retransmit on loss (NACK)                │ │
│  │ • Batch send (reduce syscalls)              │ │
│  └────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────┘
```

**Simulcast Encoding** (Client sends multiple bitrates):
```
Client sends 3 streams simultaneously:
  - High: 1920x1080 @ 5 Mbps (VP9)
  - Medium: 1280x720 @ 2.5 Mbps (VP9)
  - Low: 640x360 @ 800 Kbps (VP9)

SFU forwards optimal stream per receiver:
  - Receiver on WiFi: Forward High
  - Receiver on LTE: Forward Medium
  - Receiver on 3G: Forward Low

Advantage: Client encodes once, SFU selects (no transcoding)
Disadvantage: 3x bandwidth from client to SFU
```

**Bandwidth Estimation Algorithm** (REMB - Receiver Estimated Maximum Bitrate):
```
SFU Receiver:
  - Measures packet arrival times
  - Calculates loss rate: loss_rate = lost_packets / total_packets
  - Calculates arrival delay: delay = (recv_time[i] - recv_time[i-1]) - (rtp_ts[i] - rtp_ts[i-1])
  - Trend: if delay increasing, network congested

Formula: REMB = bitrate * (1 - loss_rate * 2.5) * delay_adjustment

Example:
  - Current bitrate: 5 Mbps
  - Loss rate: 3% → penalty 1 - (0.03 * 2.5) = 0.925
  - Delay increasing → adjustment 0.95
  - New REMB = 5 * 0.925 * 0.95 = 4.39 Mbps

RTCP feedback sent every 100-200ms to sender (low overhead)
```

**Trade-offs**:
| Design | Pros | Cons |
|--------|------|------|
| **MCU (Mixing)** | Single stream to display, low client CPU | Server CPU intensive, ~10 Mbps per output |
| **SFU (Forwarding)** | Minimal transcoding, scales easily | Client needs to decode N-1 streams |
| **SFU + Simulcast** | Optimize for heterogeneous bandwidth | Client uploads 3 streams (3x ingress) |
| **P2P (Direct)** | No server media processing | Doesn't scale beyond 4 participants |
| **Zoom's Hybrid** | Mix of SFU + on-demand transcoding | Complex, high engineering cost |

**Recommendation**: **SFU with optional server-side transcoding for screen share** (screen share sent once, transcoded for multiple resolutions, not video streams)

---

### Component 2: Network Optimization & Packet Prioritization

**Challenge**: Deliver real-time streams over congested, lossy, variable-rate networks (100 Kbps-1 Gbps range)

**Packet Prioritization Strategy**:
```
RTP Packet Queue (Per receiver):

┌─────────────────────────────────────────┐
│  Egress Queue (Priority-based)           │
│                                          │
│  ┌─────────────────────────────────┐    │
│  │ P0: Audio RTP Packets           │    │
│  │ (Always send, 128 Kbps)         │    │
│  │ Sequence: [ 1, 2, 3, ... ]      │    │
│  └─────────────────────────────────┘    │
│                                          │
│  ┌─────────────────────────────────┐    │
│  │ P1: Video IDR Frames (Key)      │    │
│  │ (Send immediately, ~10% of frames) │
│  │ Sequence: [ 100, 200, 300, ... ]   │
│  └─────────────────────────────────┘    │
│                                          │
│  ┌─────────────────────────────────┐    │
│  │ P2: Video P-frames (Delta)       │    │
│  │ (Send if bandwidth available)   │    │
│  │ Sequence: [ 101-109, 201-209 ]  │    │
│  └─────────────────────────────────┘    │
│                                          │
│  ┌─────────────────────────────────┐    │
│  │ P3: Chat + Data (Best effort)   │    │
│  │ Sequence: [ msg1, msg2, ... ]   │    │
│  └─────────────────────────────────┘    │
│                                          │
│  Scheduler: Send min(queued, available) │
│  - If 500 Kbps available:               │
│    Send all audio (128K) + video IDRs  │
│    + drop P-frames if needed            │
└─────────────────────────────────────────┘
```

**FEC (Forward Error Correction)**:
```
Original RTP packet sequence: [1, 2, 3, 4, 5]

With FEC codec (Reed-Solomon):
Packets sent:
  [1, 2, 3, 4, 5, FEC_A(1+2+3+4), FEC_B(3+4+5)]

If packet 3 lost:
  Receiver has: [1, 2, -, 4, 5, FEC_A, FEC_B]
  Recover packet 3 using: FEC_A = 1+2+3+4 → 3 = FEC_A - 1 - 2 - 4

Trade-off: Send FEC for important frames (IDRs)
  Overhead: 20% extra bandwidth
  Benefit: Recover 1 lost packet without retransmission
  RTT delay: Eliminated (no NACK → retransmit roundtrip)
```

**Adaptive Codec Selection**:
```
Network Condition Monitor (Every 2 seconds):

Measure:
  - Packet loss: loss_rate = lost / total
  - RTT: measured via RTCP
  - Available bandwidth: REMB feedback
  - CPU usage: encoder load

Decision Tree:
  if loss_rate > 10%:
    Use H.264 (lower bandwidth, more robust to loss)
    Reduce resolution to 720p
  else if available_bw < 2 Mbps:
    Use VP9 (better compression)
    Use 480p resolution
  else if available_bw > 10 Mbps AND cpu < 50%:
    Use VP9 (better quality)
    Use 1080p resolution
  else:
    Use H.264 (widely supported, lower CPU)
    Use 720p resolution

Example:
  Network: 3G, 500 Kbps available, 5% loss, CPU 30%
  Decision: H.264 @ 480p, audio 96 Kbps (total 576 Kbps)
```

**Trade-offs**:
| Approach | Pros | Cons |
|----------|------|------|
| **Adaptive Bitrate** | Smooth on variable networks | Encoder lag, complexity |
| **Fixed Bitrate** | Predictable, simple | Poor on bad networks (freezing) |
| **FEC Only** | No RTT delay on recovery | Extra 20% bandwidth always |
| **NACK Retransmission** | Bandwidth efficient (only on loss) | High RTT adds latency |
| **Hybrid (FEC + NACK)** | Fast recovery + bandwidth efficient | Complex, hard to tune |

**Recommendation**: **Adaptive bitrate + NACK for P-frames, FEC for IDR frames**

---

### Component 3: End-to-End Encryption & Key Management

**Challenge**: Secure communication for 50M concurrent users without server decryption (E2E-E2E)

**E2E Encryption Architecture**:
```
User A                                              User B
(Initiator)                                        (Recipient)

1. Generate key pair (ECDH P-256)
   privkey_A, pubkey_A
                    │
                    ├──────── pubkey_A ──────────────> Signaling Server
                                                       │
                    <────────────── pubkey_B ────────── (cached)
                    │
   Compute shared secret:
   shared_secret = ECDH(privkey_A, pubkey_B)

User A                                              User B
   │                                                 │
   ├─ Generate frame key: fk_A = HKDF(shared_secret, counter)
   │  Encrypt audio: cipher = AES-256-GCM(fk_A, audio_frame)
   │  Send: [RTP_HEADER, ENCRYPTED_PAYLOAD]
   │
   ├─────────────── RTP Packet ──────────────────────>
                    │
                    ├─ Extract frame key: fk = HKDF(shared_secret, counter)
                    ├─ Decrypt: audio = AES-256-GCM-decrypt(fk, payload)
                    └─ Decode Opus → speaker
```

**Key Distribution**:
```
Meeting Setup (1:1 call):

User A: "Call User B"
  ├─ Send SDP offer with pubkey_A in ICE ufrag
  └─ Signaling server forwards to User B

User B: Receives offer with pubkey_A
  ├─ Generate own key pair (pubkey_B, privkey_B)
  ├─ Send SDP answer with pubkey_B
  └─ Compute shared_secret = ECDH(privkey_B, pubkey_A)

User A: Receives answer with pubkey_B
  └─ Compute shared_secret = ECDH(privkey_A, pubkey_B)

Both users now have same shared_secret without server involvement!

Group Meeting (N:N):

User A calls meeting with Users B, C, D:
  ├─ Server generates group_master_key
  ├─ Encrypts with each user's pubkey separately
  ├─ Distributes: {group_key_for_B, group_key_for_C, ...}
  ├─ Each user decrypts their copy with privkey
  └─ All use same group_key to decrypt video/audio

Challenge: User joins meeting after start
  ├─ New user gets group_key from server (re-encrypted)
  └─ Cannot decrypt historical frames (PFS - Perfect Forward Secrecy)
```

**Vulnerability & Mitigation**:
```
Problem: If server is compromised, attacker can read all future messages
(since server has copies of group keys)

Solution: Periodic Key Rotation (every 1 hour)
  - Server generates new group_master_key
  - Re-encrypts for all participants
  - Old key material deleted
  - Attacker with old server backup can only read 1 hour of data

Zoom's Implementation:
  - Per-participant E2E keys (for 1:1)
  - Per-meeting group key (for group, rotated hourly)
  - Optional: Entire meeting encrypted, server can't transcode
  (Trade-off: No recording, no server-side features)
```

**Trade-offs**:
| Design | Pros | Cons |
|--------|------|------|
| **Server-side encryption (TLS)** | Recording, search, transcoding possible | Server can decrypt (compliance risk) |
| **E2E-E2E (Zoom optional)** | Users control keys, maximum privacy | Cannot search, transcode, record without user's key |
| **Perfect Forward Secrecy** | Even if key compromised, old data safe | Complex key rotation, per-message overhead |
| **Group keys (shared secret)** | Simple, efficient | One compromised user leaks all |
| **Per-participant keys** | Granular control, auditable | Complex management, higher CPU |

**Recommendation**: **Optional E2E with hybrid encryption** (like Zoom) - Server-side encryption by default (for features), E2E available for privacy-conscious users

---

## 7. Scalability & Performance

### Scaling Per Layer

#### Client Layer
- **Concurrent Connections**: 50M participants × 1 SFU per 1000 = 50K SFU instances
- **Each SFU**: 16-core CPU, 64 GB RAM, 1 Gbps NIC
- **Bandwidth per SFU**: Avg 5 participants/stream × 2.6 Mbps × 1000 = 13 Gbps per SFU
- **Total bandwidth**: 50K × 13 Gbps = 650 Pbps (realistic: optimized with compression)

#### Signaling Layer
- **WebSocket Connections**: 50M concurrent (meets scalability requirement)
- **Servers needed**: 50M / 100K connections per server = 500 signaling servers
- **Hardware**: c5.2xlarge (8 vCPU, 16 GB RAM)
- **Cost**: 500 × $0.34/hr = ~$100K/month

#### Storage Layer
- **Recording Storage**: 10M meetings/day × 2 hours avg × 5 Mbps / 8 = 625 GB/day
- **30-day retention**: 625 GB/day × 30 = 18.75 TB hot storage + S3 Glacier for archive
- **Chat Storage**: 200K RPS × 86400 sec/day = 17.28B messages/day × 1 KB = 17.28 TB/day
- **Retention**: 1 year → 6.3 PB

#### Database Layer

**PostgreSQL (Meetings, Participants)**:
- Meetings: 10M concurrent meetings with metadata (indexed)
- Participants: 50M participants, update every 30 seconds
- Read-heavy: 100K RPS for meeting lookups
- Configuration: 1 primary + 5 replicas (each c5.4xlarge)
- Sharding: Shard by meeting_id hash (100 shards) to distribute load

**DynamoDB (Sessions, Chat, Recordings)**:
- Write-heavy: 50M concurrent sessions with heartbeats every 30 sec = 1.67M writes/sec
- Chat: 200K messages/sec = 200K writes/sec
- Provisioned capacity: 2M RPS write, 5M RPS read (auto-scaling)

**Redis Cache**:
- Active sessions: 50M × 1 KB = 50 GB
- Chat message buffer: 1M recent messages × 2 KB = 2 GB
- Total: ~100 GB per region (memory bottleneck at scale)

### Sharding Strategy

**PostgreSQL Sharding** (by meeting_id):
```
meeting_id hash mod 100 = shard_id

if hash(meeting_id) % 100 < 20:
    connect to pg-shard-1.zoom.us-east-1.internal
elif hash(meeting_id) % 100 < 40:
    connect to pg-shard-2.zoom.us-east-1.internal
...
else:
    connect to pg-shard-100.zoom.us-east-1.internal

Load balancing: Each shard gets ~100K meetings on average
```

**DynamoDB Partitioning** (automatic):
```
Session Table:
  PK: session_id (auto-distributed by DynamoDB)
  Examples: session:meeting:123:user:456

DynamoDB partitions by hash(session_id), spreads across 10K+ internal partitions
Max throughput per partition: ~40K RPS
If single meeting gets hot (everyone joins at once): DynamoDB auto-scales
```

### Performance Optimizations

1. **Connection Pooling** (Postgres):
   - PgBouncer: 50K connections from application
   - Multiplexes to 500 connections to actual DB
   - Reduces connection overhead by 100x

2. **Caching Strategy**:
   - Redis: Cache active participant lists (TTL: 30 sec)
   - Memcached: Cache meeting metadata (TTL: 1 hour)
   - Local client-side cache: STUN/TURN server list (TTL: 24 hours)

3. **Batch Processing**:
   - Batch RTCP feedback: Collect 10 loss reports, send 1 aggregate
   - Batch database writes: Write session updates every 5 seconds, not per packet

4. **Compression**:
   - COMPRESS RTP headers (CRTP): Reduce IP/UDP/RTP overhead 40 bytes → 2 bytes
   - Gzip signaling messages: 20% reduction in JSON payload

5. **Prefetching**:
   - On meeting start, prefetch all participant metadata to local cache
   - Prefetch TURN server list during app startup

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios & Mitigation

| Failure | Impact | Detection | Mitigation |
|---------|--------|-----------|-----------|
| **SFU dies** | 1000 users lose video | Health check fails | Immediate reroute to backup SFU |
| **Signaling server dies** | 100K users can't join | WebSocket disconnect | Auto-reconnect to new signaling server |
| **PostgreSQL replica lag** | Stale participant info | Replication lag > 5s | Read from primary temporarily |
| **DynamoDB throttled** | Session updates fail | Write capacity exceeded | Increase provisioned capacity, drop non-critical fields |
| **TURN server overloaded** | P2P call fails | TURN response time > 5s | Fall back to direct P2P (if NAT allows) |
| **Network partition** | Region unreachable | Health check timeout | Failover to secondary region SFU |
| **Recording service fails** | Meeting can't be recorded | Record job fails | Retry with exponential backoff, notify user |
| **Full datacenter outage** | 30M concurrent users affected | All services down | Failover to secondary datacenter (5 min RTO) |

### Durability & Availability

**Replication**:
- **DynamoDB**: 3x replication (synchronous within region)
- **PostgreSQL**: Synchronous replication to backup standby (RPO = 0)
- **Redis**: Async replication across 3 nodes
- **Recording**: Write to S3 multi-region (15-min RTO)

**Backup Strategy**:
- Daily snapshots: PostgreSQL, DynamoDB
- Continuous replication: All databases to secondary region
- RTO: 5 minutes for any single service
- RPO: 1 minute for user data

**Circuit Breaker** (for TURN server):
```python
class TURNCircuitBreaker:
    def __init__(self):
        self.consecutive_failures = 0
        self.state = "CLOSED"  # CLOSED, OPEN, HALF_OPEN

    def call_turn_server(self):
        if self.state == "OPEN":
            return self.fallback_p2p()

        try:
            response = turn_client.allocate(timeout=5s)
            self.consecutive_failures = 0
            self.state = "CLOSED"
            return response
        except TimeoutError:
            self.consecutive_failures += 1
            if self.consecutive_failures >= 3:
                self.state = "OPEN"  # Stop using for 1 minute
            raise

# Usage
try:
    turn_response = breaker.call_turn_server()
except CircuitBreakerOpen:
    # Try P2P directly if client behind NAT permits
    turn_response = None
```

---

## 9. Monitoring & Observability

### Key Metrics

| Metric | Target | Collection |
|--------|--------|-----------|
| **Quality** | | |
| Video Start Time | <2s | Client SDK |
| Audio Latency (E2E) | <150ms | RTC stats API |
| Video Latency (E2E) | <200ms | RTC stats API |
| Packet Loss | <2% | RTCP reports |
| Jitter | <30ms | RTCP reports |
| **Reliability** | | |
| Meeting Join Success Rate | >99.5% | Server logs |
| Call Drop Rate | <0.5% | Client error reporting |
| Crash Rate | <0.01% | Client analytics |
| API Error Rate | <0.1% | Application logs |
| **Performance** | | |
| SFU CPU Usage | 40-70% | Prometheus |
| Memory Usage | <80% | CloudWatch |
| Network Packet Loss | <0.01% | ISP monitoring |
| Signaling Latency p99 | <100ms | Service logs |
| Recording Completion Rate | >99% | S3 logs |

### Logging & Tracing

**Call Quality Analysis** (Per session):
```json
{
  "session_id": "session:uuid",
  "meeting_id": "meeting:uuid",
  "participant_id": "participant:uuid",
  "call_start": "2024-03-15T10:00:00Z",
  "call_duration_sec": 3600,
  "audio_codec": "opus",
  "video_codec": "vp9",
  "initial_bitrate": 5000,
  "avg_bitrate": 4200,
  "max_bitrate": 5500,
  "avg_packet_loss": 0.5,
  "max_packet_loss": 3.2,
  "avg_jitter_ms": 12,
  "avg_rtt_ms": 45,
  "encoder_cpu_usage_pct": 35,
  "decoder_cpu_usage_pct": 28,
  "video_resolution": "1920x1080",
  "video_frame_rate": 30,
  "audio_sample_rate": 48000,
  "audio_input_level": -18,  # dBFS (dB Full Scale)
  "audio_output_level": -22,
  "speakers_count": 8,
  "screen_share_active": true,
  "recording_enabled": false,
  "mute_events": [
    {"type": "audio_mute", "timestamp": "10:05:30Z", "duration_sec": 300}
  ],
  "network_events": [
    {"type": "bandwidth_drop", "timestamp": "10:15:00Z", "from_mbps": 5, "to_mbps": 2}
  ],
  "abnormalities": [
    "high_packet_loss (3.2% at 10:25)",
    "audio_dropout (500ms at 10:35)"
  ]
}
```

**Distributed Trace** (Meeting join):
```
Meeting Join Trace (trace_id: abc123)
  │
  ├─ [Signaling] Authenticate (50ms)
  │  └─ [DB] Query user permissions (15ms)
  │
  ├─ [Signaling] Fetch active participants (80ms)
  │  └─ [DB] Query participants (35ms)
  │  └─ [Cache] Fetch participant metadata (20ms)
  │
  ├─ [Signaling] Assign SFU (100ms)
  │  └─ [Config] Get least-loaded SFU (30ms)
  │
  ├─ [Client] WebRTC Setup (500ms)
  │  └─ [STUN] Gather candidates (200ms)
  │  └─ [Signaling] SDP exchange (100ms)
  │  └─ [DTLS] Handshake (200ms)
  │
  └─ Total: ~730ms from join click to first frame (target: <2s) ✓
```

---

## 10. Trade-offs & Alternatives

### Decision Table

| Decision | Chosen | Alternatives | Reason |
|----------|--------|--------------|--------|
| **Media Forwarding** | SFU | MCU, P2P | Scales to 1000+ participants, minimal server CPU |
| **Transport Protocol** | WebRTC (UDP) + TCP fallback | RTMP, RTSP | WebRTC is standard, handles NAT/firewalls |
| **Audio Codec** | Opus | AAC, PCMU | Opus: adaptive bitrate (6-510 Kbps), low latency |
| **Video Codec** | VP9 primary, H.264 fallback | AV1, H.265 | VP9: royalty-free, good compression, widely supported |
| **Encryption** | Optional E2E + server TLS | Pure E2E, no encryption | Hybrid balances privacy + features (recording, transcoding) |
| **Session Store** | Redis (hot) + DynamoDB (persistent) | PostgreSQL only | Redis: sub-millisecond TTL cleanup, DynamoDB: auto-scale |
| **Meeting DB** | PostgreSQL + sharding | MongoDB, DynamoDB | PostgreSQL: ACID, strong consistency for meeting state |
| **Recording Format** | MP4 + H.264 | WebM, MKV, HLS | MP4: widely compatible, good compression, works offline |
| **CDN for Recordings** | AWS CloudFront | Akamai, Cloudflare | CloudFront: integrated with S3, lower cost |
| **TURN Server** | Self-hosted fleet | 3rd-party (Twilio) | Self-hosted: lower cost at scale, faster deployment |

### Trade-off Analysis

#### Centralized Transcoding vs Simulcast
```
Simulcast (Client sends 3 bitrates):
  ✓ SFU doesn't transcode (CPU-light)
  ✓ Immediate adaptation (no encoding delay)
  ✗ 3x client uplink bandwidth
  ✗ Higher client CPU (3 encoders)

Centralized Transcoding (SFU transcodes 1 stream):
  ✓ Optimal client uplink (1x)
  ✓ Lower client CPU
  ✗ Server CPU intensive (one per receiver)
  ✗ Encoding delay adds latency

Zoom's Solution: SIMULCAST FOR COMMON CASES
  - Most meetings: 2-5 participants
  - Send simulcast for mainstream bitrates (480p, 720p, 1080p)
  - On-demand transcode for rare cases (unusual bandwidth)
```

#### Recording Architecture
```
Real-time Composite Recording (MCU approach):
  ✓ Single file with all participants visible
  ✗ Server CPU to mix audio + video
  ✗ Only 1 view available (who's speaking)

Parallel Stream Recording (SFU approach):
  ✓ Lower server CPU (just mux separate streams)
  ✓ Post-process for different views (speaker, gallery)
  ✗ Larger file size (N streams)
  ✗ More complex post-processing

Zoom's Solution: PARALLEL SFU RECORDING
  - Record each participant's stream separately
  - Post-process: combine audio + create video layouts
  - Benefits: Low real-time cost, flexible output
```

---

## 11. Summary

Zoom is a real-time video conferencing platform serving 300M+ users with 50M concurrent participants. The architecture uses Selective Forwarding Units (SFUs) to forward video streams from each participant to others with adaptive bitrate control, minimizing server CPU while scaling to 1000s of concurrent participants per server. Signaling is handled via WebSocket for low-latency SDP/ICE exchange, while media transport uses WebRTC with end-to-end optional encryption. The system employs sophisticated packet prioritization (audio > video IDRs > video frames > chat), bandwidth estimation (REMB), and adaptive codec selection to handle networks ranging from 100 Kbps to 1 Gbps. PostgreSQL stores meeting metadata with sharding; DynamoDB provides scalable session state; Redis caches active participant lists. Recording is handled via parallel stream capture with post-processing for layout generation. Reliability is achieved through circuit breakers, health checks, and multi-region failover with <5-minute RTO.

---

## 12. References

1. **WebRTC Specification**: [RFC 8825 - WebRTC Overview](https://tools.ietf.org/html/rfc8825) — Core WebRTC standards and protocols
2. **REMB Algorithm**: [Transport-Wide Congestion Control (draft-holmer-rmcat-transport-wide-cc)](https://tools.ietf.org/html/draft-holmer-rmcat-transport-wide-cc-02) — Bandwidth estimation in video conferencing
3. **Opus Audio Codec**: [RFC 6716 - Definition of the Opus Audio Codec](https://tools.ietf.org/html/rfc6716) — Audio compression and latency optimization
4. **Zoom Scaling Architecture**: [How Zoom Works Behind The Scenes](https://blog.zoom.us/blog/2020/04/how-zoom-works-behind-the-scenes/) — Zoom's own technical overview
5. **SFU vs MCU Comparison**: [Selective Forwarding Unit (SFU) vs Multipoint Control Unit (MCU)](https://www.wowza.com/blog/sfu-vs-mcu) — Architecture trade-offs
6. **WebRTC Performance**: [Google's WebRTC Research](https://chromium.googlesource.com/external/webrtc) — Open-source WebRTC implementation
7. **Network Resilience**: [Netflix's Chaos Engineering](https://netflix.github.io/hystrix/) — Fault tolerance patterns (applicable to real-time systems)
8. **Distributed Systems**: [Designing Data-Intensive Applications](https://dataintensive.fund/) — Scalability, replication, consensus
