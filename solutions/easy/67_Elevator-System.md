# System Design: Elevator System

## 1. Requirements Clarification

### Functional Requirements
- Call elevators from any floor (up/down buttons, remote call)
- Transport passengers between floors
- Display current floor and direction
- Handle up to 10 passengers per car
- Support multiple car configurations (express, local)
- Emergency stop and alarm functionality
- Door open/close automation
- Weight/overload detection
- Destination floor memory and routing
- Status monitoring and reporting
- Energy efficiency (sleep mode when idle)

### Non-Functional Requirements
- **Availability**: 99.99% (high availability, redundant systems)
- **Safety**: Never drop a car mid-shaft (multiple redundant brakes)
- **Latency**: < 2 seconds for door open/close
- **Reliability**: MTTF (Mean Time To Failure) > 10 years
- **Scalability**: Support up to 16 cars per control system
- **Efficiency**: Minimize energy use (regenerative braking)
- **Compliance**: Safety codes (ASME, IEC, ISO)
- **Responsiveness**: Assign car within 3 seconds of call

### Out of Scope
- IoT-based predictive maintenance
- AI-based learning of traffic patterns
- Mobile app-based call buttons
- Facial recognition for access control
- Multi-building coordination (separate systems)

---

## 2. Back-of-the-Envelope Estimation

### Building & Elevator Configuration
```
Building specifications:
- Height: 30 floors (100 meters, typical office building)
- Floor height: 3.5 meters (14 feet)
- Lobby to roof: 30 × 3.5 = 105 meters
- Peak traffic: 9-10am, 5-6pm

Elevator system:
- Number of cars: 6 elevators
- Car capacity: 10 passengers (1000 kg)
- Car weight: 1500 kg (empty)
- Max speed: 4 m/sec (8.9 mph, typical)
- Acceleration: 1 m/sec² (comfortable range: 0.5-1.5)
- Door cycle time: 3 seconds (open 1 sec, close 1 sec, buffer 1 sec)
```

### Traffic Estimation
```
Daily building occupancy: 2,000 employees
Peak arrival (9-10am):
- 80% arrive within 1 hour = 1,600 people
- Assume average 3 people per elevator trip
- Trips needed: 1,600 / 3 = 533 trips
- Available time: 60 minutes
- Required: ~9 trips/minute = 1 trip per 6.5 seconds

Single elevator cycle:
- Lobby call + travel (to 10th floor): 10 sec
- Door open/close: 3 sec
- Total: 13 seconds per trip

With 6 elevators:
- Capacity: 6 elevators × (60 / 13) = 6 × 4.6 = 27 trips/min
- Comfortable headroom: 27 / 9 required = 3x (excellent)

Wait time analysis:
- Average interarrival time: 60 / 9 = 6.67 seconds
- With 6 elevators: Average wait = 6.67 / 6 = 1.1 seconds
- 95th percentile wait: ~10-15 seconds (acceptable)
```

### Elevator Movement Calculations
```
Travel time (Lobby to 30th floor, 4 m/sec):
- Distance: 30 × 3.5 = 105 meters
- Acceleration time: 4 m/sec / 1 m/sec² = 4 seconds (covers 8 meters)
- Cruise time: (105 - 8) / 4 = 24.25 seconds
- Deceleration time: 4 seconds
- Total: 4 + 24.25 + 4 = 32.25 seconds

Typical trip:
- Lobby to 15th floor: 14 × 3.5 / 4 ≈ 12 seconds
- Door cycles (pick up + drop): 6 seconds
- Total: ~18 seconds per trip

Throughput:
- 6 elevators × (60 / 18) = 20 trips/minute
- Peak demand: ~10 trips/minute (comfortable 2x capacity)
```

### Power Consumption
```
Power per elevator:
- Motor: 10 kW at full load (10 passengers)
- Lighting: 2 kW (constant)
- Controls: 0.5 kW (HVAC, fans)
- Total: 12.5 kW (in motion)

Energy per trip (10 seconds in motion):
- 12.5 kW × 10 sec / 3600 = 0.035 kWh
- Daily: 100 trips × 0.035 = 3.5 kWh per elevator
- 6 elevators: 21 kWh/day
- Monthly: 630 kWh
- Annual: 7,560 kWh

Cost:
- At $0.15/kWh: ~$1,134/year per elevator
- 6 elevators: ~$6,800/year in electricity
- Regenerative braking (downward): -30% = -$2,000/year savings
- Net annual cost: ~$4,800
```

---

## 3. API Design

### Control System API

#### Call Elevator Request
```
POST /elevators/call
Request:
{
  "floor": 5,
  "direction": "up",  // up, down, or omitted for immediate
  "source": "wall_button_5_up",  // identifier
  "timestamp": 1710701400000
}

Response (202 Accepted):
{
  "call_id": "call_abc123",
  "assigned_car": 3,
  "estimated_arrival_sec": 8,
  "estimated_floor_arrival": "2026-03-17T12:30:08Z",
  "status": "assigned"
}

Response (503 Service Unavailable):
{
  "error": "all_elevators_out_of_service",
  "message": "No elevators available"
}
```

#### Car Status Query
```
GET /elevators/cars/{car_id}/status
Response (200 OK):
{
  "car_id": 3,
  "current_floor": 5,
  "direction": "up",  // up, down, idle
  "doors_state": "closed",  // open, closed, opening, closing
  "passenger_count": 8,
  "weight_kg": 8000,
  "destination_floors": [8, 12, 15, 22],
  "next_stop": 8,
  "time_to_next_floor_sec": 6,
  "status": "operational",  // operational, maintenance, emergency_stop
  "battery_backup_percent": 95,
  "last_inspection": "2026-03-10T00:00:00Z"
}
```

#### Emergency Stop
```
POST /elevators/emergency-stop
Request:
{
  "car_id": 3,
  "reason": "passenger_discomfort",
  "timestamp": 1710701400000
}

Response (200 OK):
{
  "status": "emergency_stop_activated",
  "car_id": 3,
  "alarm_triggered": true,
  "emergency_services_notified": false,
  "current_floor_approx": 5.7,  // Between floors
  "time_to_nearest_floor_sec": 2
}
```

#### Destination Floor Selection (Inside Car)
```
POST /elevators/cars/{car_id}/select-floor
Request:
{
  "car_id": 3,
  "destination_floor": 22,
  "passenger_id": "anon_12345"
}

Response (200 OK):
{
  "car_id": 3,
  "destination_added": true,
  "destination_floors": [8, 12, 15, 22],
  "position_in_queue": 4,
  "estimated_arrival_sec": 45
}
```

#### Building Utilization Report
```
GET /elevators/analytics/utilization
Query params:
  start_time=2026-03-17T00:00:00Z
  end_time=2026-03-17T23:59:59Z

Response (200 OK):
{
  "period": {
    "start": "2026-03-17T00:00:00Z",
    "end": "2026-03-17T23:59:59Z"
  },
  "total_trips": 1247,
  "average_passengers_per_trip": 6.8,
  "peak_hour": "09:00-10:00",
  "peak_hour_trips": 187,
  "average_wait_time_sec": 12.4,
  "wait_time_95th_percentile_sec": 28,
  "average_trip_duration_sec": 45.2,
  "energy_consumed_kwh": 21.5,
  "peak_floor": 10,
  "popular_routes": [
    {"from": 1, "to": 10, "count": 145},
    {"from": 1, "to": 5, "count": 134},
    {"from": 1, "to": 15, "count": 120}
  ]
}
```

---

## 4. Data Model / Schema Design

### Control System State

#### Elevator Car State (Real-time, in-memory)
```python
class ElevatorCarState:
    car_id: int  # 1-6
    current_floor: float  # 1.0, 5.5 (between floors), 10.0
    direction: str  # 'up', 'down', 'idle'

    # Movement state
    is_moving: bool
    velocity_m_sec: float  # 0-4.0
    acceleration_m_sec2: float  # -1 to +1

    # Door state
    doors_state: str  # 'closed', 'opening', 'open', 'closing'
    door_open_duration_sec: float

    # Passenger & load
    passenger_count: int  # 0-10
    weight_kg: int  # 1500 (empty) to 11500 (full)
    is_overweight: bool  # if > 10000 kg

    # Destination queue
    destination_floors: List[int]  # [5, 8, 12, 15] (sorted)
    next_stop_floor: int

    # System status
    status: str  # 'operational', 'emergency_stop', 'maintenance', 'out_of_service'
    battery_backup_percent: int  # 0-100 (for emergency descent)
    temperature_c: float  # Motor temp
    door_cycle_count: int  # Maintenance tracking

    # Timestamps
    last_floor_timestamp: datetime
    door_operation_start: Optional[datetime]
    current_request_time: datetime

Example instance:
Car 3: floor=5.2, direction='up', passengers=8, destinations=[8,12,15,22]
```

#### Call Button State
```python
class CallButtonState:
    button_id: str  # 'floor_5_up', 'floor_10_down'
    floor: int  # 1-30
    direction: str  # 'up' or 'down'

    is_active: bool  # Someone pressed it
    timestamp_pressed: datetime
    assigned_car: int  # 1-6
    time_until_arrival_sec: float
    acknowledged: bool  # LED light on/off

Example:
Button floor_5_up: active=true, car=3, eta=8 sec, led=on
Button floor_15_down: active=false, led=off
```

#### Call Request Log (Persistent)
```sql
CREATE TABLE elevator_calls (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  button_id VARCHAR(50) NOT NULL,
  floor INT NOT NULL,
  direction VARCHAR(10) NOT NULL,
  assigned_car INT,
  call_timestamp TIMESTAMP NOT NULL DEFAULT NOW(),
  car_arrival_timestamp TIMESTAMP,
  passenger_boarded_timestamp TIMESTAMP,
  passenger_discharged_timestamp TIMESTAMP,
  wait_time_sec INT,
  trip_duration_sec INT,

  INDEX idx_timestamp (call_timestamp),
  INDEX idx_floor (floor),
  INDEX idx_car (assigned_car)
);
```

#### Elevator Status Log (Persistent)
```sql
CREATE TABLE elevator_status_log (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  car_id INT NOT NULL,
  timestamp TIMESTAMP NOT NULL,
  floor DECIMAL(4, 2),
  direction VARCHAR(10),
  door_state VARCHAR(20),
  passenger_count INT,
  weight_kg INT,
  status VARCHAR(50),
  temperature_c DECIMAL(5, 2),
  battery_percent INT,

  INDEX idx_timestamp (timestamp),
  INDEX idx_car (car_id)
);

Data frequency: Every 1 second per car
Daily records: 6 cars × 86,400 sec = 518K records
Storage: ~50 MB/day
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌──────────────────────────────────────────────────────────────────┐
│                   PHYSICAL BUILDING                               │
│  (30 floors, hallways with call buttons)                         │
│                                                                   │
│  Lobby: [Call Panel]↔[Elevator Shaft 1] ... [Elevator Shaft 6]  │
│         Floor 1-30 with wall buttons (up/down)                  │
│                                                                   │
│  Inside Cars: [Display] [Floor buttons] [Emergency]             │
└────────┬─────────────────────────────────────────────────────────┘
         │ Cables, sensors, motors
         │
         ▼
┌──────────────────────────────────────────────────────────────────┐
│            ELEVATOR CONTROL SYSTEM (ECS)                         │
│            (Safety Critical, Real-time)                          │
├──────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  Real-time Controller (RTOS, runs 100Hz loop)             │ │
│  │  - Position calculation (integrate velocity)              │ │
│  │  - Motor control (PWM to motors)                          │ │
│  │  - Brake management (redundant hydraulic + magnetic)      │ │
│  │  - Door operation (open/close sequences)                  │ │
│  │  - Safety checks (overweight, speed, jerk limits)         │ │
│  └────────────────────────────────────────────────────────────┘ │
│                            ▲                                      │
│                            │ (1 KHz feedback loop)                │
│  ┌────────────────────────┘────────────────────────────────────┐ │
│  │                                                              │ │
│  │  Scheduling Algorithm (100 Hz)                              │ │
│  │  - Elevator call assignment                                │ │
│  │  - Destination floor sequencing                            │ │
│  │  - Direction changes                                       │ │
│  │  - Stuck detection                                         │ │
│  └──────────────────────────────────────────────────────────┬─┘ │
│                                                              │    │
│  ┌─────────────────────────────────────────────────────────┴──┐ │
│  │  I/O Modules                                               │ │
│  │  - Floor sensors (6 per shaft)                             │ │
│  │  - Door sensors (open/closed limit switches)               │ │
│  │  - Weight sensors (load cell)                              │ │
│  │  - Motor encoders (position feedback)                      │ │
│  │  - Call buttons (wired inputs, 60 total)                   │ │
│  │  - LEDs on buttons (60 controlled outputs)                 │ │
│  │  - Motor drivers (6 independent)                           │ │
│  │  - Brake solenoids (12 redundant, 2 per car)               │ │
│  └──────────────────────────────────────────────────────────┘ │
│                                                                   │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │  Safety Interlocks (Hardware, fail-safe)                   │ │
│  │  - Speed monitor: Cut power if > 4.5 m/sec                │ │
│  │  - Jerk limiter: No acceleration > 1.5 m/sec²            │ │
│  │  - Door safety: Close door when moving                     │ │
│  │  - Overload: Stop if weight > 10000 kg                     │ │
│  │  - Pit switch: Prevent lowering below floor 1              │ │
│  │  - Terminal velocity: Prevent over-speed                   │ │
│  └──────────────────────────────────────────────────────────┘ │
│                                                                   │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │  Remote Monitoring & Logging                               │ │
│  │  - Log all events to flash memory                          │ │
│  │  - Periodic sync with cloud (every 5 minutes)             │ │
│  │  - Alarm notifications (network + analog)                  │ │
│  └──────────────────────────────────────────────────────────┘ │
│                                                                   │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │  Backup & Emergency Systems                                │ │
│  │  - Battery backup (power for descent to floor 1)           │ │
│  │  - Emergency brakes (passive, spring-applied)              │ │
│  │  - Manual door opener (for rescue)                         │ │
│  │  - Emergency alarm (speaker, light, ringer)                │ │
│  └──────────────────────────────────────────────────────────┘ │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘
         │ Ethernet (non-safety critical)
         │ GSM modem (remote notifications)
         │
         ▼
┌──────────────────────────────────────────────────────────────────┐
│                    CLOUD MONITORING                               │
│  (Non-critical, best-effort communication)                       │
├──────────────────────────────────────────────────────────────────┤
│                                                                   │
│  Status Logging: Record all elevator events (for analytics)      │
│  Remote Diagnostics: Technicians can query status                │
│  Predictive Maintenance: Identify wear patterns                  │
│  Building Analytics: Peak hours, usage patterns                  │
│  Alerts: Email/SMS for service required                          │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘
```

### Component Table

| Component | Technology | Responsibility | Redundancy |
|-----------|-----------|-----------------|-----------|
| **Real-time Controller** | Siemens S7-1200 PLC | Motor control, safety, scheduling | Hot standby PLC |
| **Motor Drives** | ABB ACS380 VFD | Power control, ramp up/down | Single (fail to safe) |
| **Hydraulic Brakes** | Schindler REM 200 | Grip to shaft (primary stopping) | 2x per car |
| **Magnetic Brakes** | Spring-applied solenoid | Fail-safe (no power = locked) | 2x per car |
| **Floor Sensors** | Inductive proximity | Detect exact floor position | 2x (redundant) |
| **Door Sensors** | Limit switches | Confirm open/closed | 2x each |
| **Load Cell** | Strain gauge | Measure passenger weight | Single (safety-critical threshold) |
| **Battery Backup** | UPS 48V | Power for descent to floor 1 | Single (sized for worst case) |
| **Emergency Brake** | Spring-applied passive | Arresting if power lost mid-shaft | Always engaged when not powered |
| **Monitoring Modem** | Siemens iLogic | Upload logs, receive alerts | Best effort (UDP) |

### Core Workflow

#### Call Button Pressed (Up at Floor 5)
```mermaid
sequenceDiagram
    participant Passenger as Passenger
    participant Button as Call Button (5-UP)
    participant PLC as PLC Controller
    participant Algorithm as Scheduling Algorithm
    participant MotorCtrl as Motor Driver (Car 3)
    participant Display as Car Display

    Passenger->>Button: Press "UP" button
    Button->>Button: Illuminate LED (acknowledgment)
    Button->>PLC: Electrical signal (contact closed)

    PLC->>Algorithm: Process call {floor: 5, direction: up}
    Algorithm->>Algorithm: Evaluate all cars
    Algorithm->>Algorithm: Score each car:
    Note over Algorithm: Car 1: floor=2, direction=up, score=1<br/>Car 3: floor=10, direction=down, score=5<br/>Car 5: floor=1, direction=idle, score=3<br/>Choose Car 3 (lowest score = best)

    Algorithm->>PLC: Assign car 3 to floor 5 up
    PLC->>PLC: Add floor 5 to Car 3 destination queue

    MotorCtrl->>MotorCtrl: Current position: 10.0 (floor 10)
    MotorCtrl->>MotorCtrl: Direction: going down
    MotorCtrl->>MotorCtrl: New destination: 5 (already in queue)

    PLC->>Button: LED stays on (waiting for car)
    PLC->>Display: Update car display "5 DOWN"

    Note over MotorCtrl: Car descends from 10 → 9 → 8 → 7 → 6 → 5
    Note over MotorCtrl: Each floor takes 3-5 seconds

    MotorCtrl->>MotorCtrl: Reaching floor 5 (door close to sensor)
    MotorCtrl->>MotorCtrl: Decelerate to stop
    MotorCtrl->>PLC: Floor reached (sensor signal)

    PLC->>Button: Turn off LED (car arrived)
    PLC->>MotorCtrl: Open doors (solenoid signal)
    MotorCtrl->>MotorCtrl: Open door (3 seconds)

    Passenger->>Display: See "Car 3 Floor 5" on wall
    Passenger->>Button: Walk into car
    Passenger->>MotorCtrl: Select floor 22 (press button inside car)

    MotorCtrl->>MotorCtrl: 3 second door open time
    MotorCtrl->>PLC: Door timeout, start closing
    MotorCtrl->>MotorCtrl: Close door (3 seconds)
    MotorCtrl->>PLC: Door fully closed (limit switch signal)
```

#### Destination Floor Selection (Inside Car)
```mermaid
sequenceDiagram
    participant Passenger as Passenger
    participant InCarPanel as Floor Button (22)
    participant MotorCtrl as Motor Driver
    participant Scheduler as Algorithm
    participant Display as Car Display

    Passenger->>InCarPanel: Press button 22
    InCarPanel->>MotorCtrl: Signal floor 22 selected

    MotorCtrl->>Scheduler: Destination {car: 3, floor: 22}
    Scheduler->>Scheduler: Optimize route
    Scheduler->>Scheduler: Sequence: [5, 8, 12, 15, 22]
    Scheduler->>MotorCtrl: Updated destination queue

    MotorCtrl->>MotorCtrl: Start moving
    MotorCtrl->>MotorCtrl: Doors close (if open)
    MotorCtrl->>MotorCtrl: Accelerate upward
    MotorCtrl->>Display: Show "CAR 3 ↑ FLOOR 22"
    MotorCtrl->>Display: Show "NEXT STOP: 8"

    loop Until floor 22
        MotorCtrl->>MotorCtrl: Check floor sensors
        alt At intermediate stop (8, 12, 15)
            MotorCtrl->>MotorCtrl: Decelerate to stop
            MotorCtrl->>MotorCtrl: Open doors
            MotorCtrl->>MotorCtrl: Wait 3 seconds
            MotorCtrl->>MotorCtrl: Close doors
            MotorCtrl->>Display: Update next stop
        end
    end

    MotorCtrl->>MotorCtrl: Reaching floor 22
    MotorCtrl->>MotorCtrl: Decelerate carefully
    MotorCtrl->>MotorCtrl: Stop at floor 22
    MotorCtrl->>MotorCtrl: Open doors
    Display->>Passenger: "FLOOR 22 - DOORS OPEN"
```

#### Emergency Stop Scenario
```mermaid
sequenceDiagram
    participant Passenger as Passenger
    participant EmergencyBtn as Emergency Button
    participant MotorCtrl as Motor Driver
    participant Brake as Hydraulic Brake
    participant Alarm as Alarm System
    participant PLC as PLC

    Passenger->>EmergencyBtn: Press emergency stop
    EmergencyBtn->>MotorCtrl: Emergency signal

    MotorCtrl->>MotorCtrl: Cut motor power immediately
    MotorCtrl->>Brake: Engage brakes (solenoid release)
    Brake->>Brake: Spring pressure engages pads
    MotorCtrl->>Alarm: Trigger alarm (speaker + light)

    Note over Brake: Deceleration: 1-2 m/sec² (safe for standing passengers)
    Note over MotorCtrl: Distance to stop: velocity² / (2 × deceleration)<br/>At 2 m/sec: 2² / (2 × 1.5) = 1.3 meters

    MotorCtrl->>PLC: Safety status check
    alt Car between floors
        MotorCtrl->>MotorCtrl: Stay put (gravity held by brake)
        MotorCtrl->>Alarm: Activate intercom
        Passenger->>Alarm: Push talk button
        Alarm->>Building: Send help signal
    else Car at floor
        MotorCtrl->>MotorCtrl: Move to nearest floor (if needed)
        MotorCtrl->>MotorCtrl: Open doors
        Alarm->>Passenger: "Help is coming"
    end
```

### Step-by-Step Process

**1. Call Button Pressed (Up at Floor 5)**
- Passenger presses "UP" button at floor 5
- Button sends electrical signal to PLC
- LED on button illuminates (acknowledges press)
- PLC receives signal and records: {floor: 5, direction: up, timestamp}

**2. Elevator Assignment**
- Scheduling algorithm evaluates all 6 cars
- Scores each car based on: current floor, direction, passengers
- Selects car with best score (e.g., Car 3 going up at floor 10)
- Car 3 is assigned; destination floor 5 added to queue
- Button LED remains on until car reaches floor 5

**3. Elevator Movement**
- Car 3 continues up to remaining stops (8, 12, 15)
- After dropping passengers, car direction reverses (now going down)
- Car accelerates from floor 15 down toward floor 5
- Speed ramps smoothly (comfort: 1 m/sec² acceleration)

**4. Arrival at Floor 5**
- Car 5 approaches floor 5 (sensor detects proximity)
- Motor begins deceleration (1 m/sec² over ~1 second)
- Car stops precisely at floor 5 (inductive sensor alignment)
- Button LED turns off (confirmation: car arrived)
- Doors begin opening (3 second cycle)

**5. Passenger Boarding**
- Doors fully open at floor 5
- Passenger enters car
- Doors remain open for 3 seconds (default dwell time)
- Passenger presses floor 22 button inside car
- Button 22 is added to car destination queue

**6. Door Closing & Departure**
- Doors close after 3 seconds (or sooner if no more entries)
- Floor 22 is now next destination (after other stops)
- Motor accelerates car upward
- Display shows "CAR 3 ↑ FLOOR 22"

**7. En Route Stops**
- Car stops at intermediate floors (8, 12, 15) if passengers exit/board
- Each stop: decelerate, open doors (3 sec), close doors (3 sec)
- Resume upward motion

**8. Final Destination (Floor 22)**
- Car approaches floor 22
- Decelerate to stop at exact position
- Open doors fully
- Passenger exits
- Doors close after dwell time
- Car becomes idle (waiting for next call)

---

## 6. Deep Dive

### Component 1: Call Assignment Algorithm (Scheduling)

#### Scoring Algorithm
```
Goal: Minimize average wait time + travel time

For each car, calculate score:

Score = α×Wait + β×Travel + γ×Direction + δ×Load

Where:
α=0.5, β=0.3, γ=0.1, δ=0.1 (weights)

Wait component:
- Average wait time for queued passengers
- Higher score if car has many stops ahead
- Penalty: heavy queue = poor score

Travel component:
- Distance from car to calling floor
- Upward travel: if (call.floor > car.floor) score += distance
- Downward travel: if (call.floor < car.floor) score += distance

Direction component:
- If call up and car going up: reward (score -= 10)
- If call down and car going down: reward (score -= 10)
- If call opposite direction: penalty (score += 10)

Load component:
- If car full (10 passengers): penalty (score += 20)
- If car has seats: reward (score -= 5)

Selection:
- Choose car with MINIMUM score
- Lower score = better fit
```

#### Example Scoring
```
Call: Floor 5, UP

Car 1: floor=2, direction=up, passengers=6, queue=[3,4,7]
  wait = 3 (queued stops) × 5 = 15
  travel = |5-2| = 3
  direction = -10 (same direction up)
  load = -5 (seats available)
  score = 0.5×15 + 0.3×3 + 0.1×(-10) + 0.1×(-5) = 6.4

Car 3: floor=10, direction=down, passengers=8, queue=[8,5]
  wait = 2 × 5 = 10
  travel = |5-10| = 5 (going opposite, will reverse)
  direction = +10 (opposite direction)
  load = 0 (nearly full)
  score = 0.5×10 + 0.3×5 + 0.1×10 + 0.1×0 = 9.0

Car 5: floor=1, direction=idle, passengers=0, queue=[]
  wait = 0 (no queue)
  travel = |5-1| = 4
  direction = 0 (idle, will go up)
  load = -5 (empty)
  score = 0.5×0 + 0.3×4 + 0.1×0 + 0.1×(-5) = 0.7

Winner: Car 5 (score 0.7) - empty car at floor 1, fastest response
```

#### Trade-offs Table

| Strategy | Avg Wait | Fairness | Complexity | Usage |
|----------|----------|----------|-----------|-------|
| **Nearest Car** | Moderate | Good (distribution) | Low | Small buildings |
| **Weighted Scoring** | Good | Good (multiple factors) | Medium | Most buildings (recommended) |
| **SCAN (Elevator Algo)** | Excellent | Moderate (queue-based) | Medium | High-traffic buildings |
| **Destination-based** | Good | Poor (remote calls wait) | High | Large buildings (30+ floors) |

---

### Component 2: Motion Control & Safety

#### Velocity Profile (Acceleration, Cruise, Deceleration)
```
Target: Smooth, comfortable motion with acceleration limit 1 m/sec²

Acceleration phase (0 to 4 m/sec):
- Duration: 4 / 1 = 4 seconds
- Distance covered: 0.5 × a × t² = 0.5 × 1 × 16 = 8 meters
- Elevator position: 0 → 8 meters

Cruise phase (constant 4 m/sec):
- Distance per floor: 3.5 meters
- Time per floor: 3.5 / 4 = 0.875 seconds
- Example (floor 1 to 10): 30 meters, 7.5 seconds

Deceleration phase (4 m/sec to 0):
- Duration: 4 seconds
- Distance: 8 meters (same as acceleration)
- Gentle stop (1 m/sec² deceleration = comfort)

Example trip: Floor 1 to Floor 10
Total distance: 30 meters
Accel: 8 meters (4 sec)
Cruise: 30 - 8 - 8 = 14 meters (14/4 = 3.5 sec)
Decel: 8 meters (4 sec)
Total time: 11.5 seconds (+ door time 6 sec = 17.5 sec total)
```

#### Safety Interlocks (Hardware)
```
1. Speed Monitor (redundant):
   - Sensor A: Monitors actual speed via encoder
   - Sensor B: Separate tachometer
   - If either detects > 4.5 m/sec: Cut power + apply brakes
   - Threshold: 12.5% above normal max (4.0)

2. Jerk Limiter (rate of acceleration change):
   - Measure acceleration change per cycle (100 Hz)
   - If jerk > 2.5 m/sec³: Reduce motor power
   - Prevents sudden lurches (comfortable for passengers)

3. Brake Redundancy:
   - Hydraulic brake (primary): Controlled release, smooth stopping
   - Magnetic brake (secondary): Spring-engaged (no power = locked)
   - If hydraulic fails: Magnetic engages (safe stop in ~50 meters)
   - If both fail: Car tension cables hold position (can't fall)

4. Terminal Velocity Protection:
   - If car loses power mid-shaft (power failure)
   - Gravity accelerates car downward
   - Magnetic brake engages within 200ms (fail-safe)
   - Deceleration: ~2 m/sec² (safe for passengers)
   - Stopping distance: 4 m/sec / (2 × 2) = 1 meter (within shaft)

5. Overweight Protection:
   - Load cell measures total weight
   - Threshold: 10,000 kg (10 passengers × 1000 kg + 1500 kg car)
   - If exceeded: Prevent departure, sound alarm
   - Safety factor: 1.5× (can hold 15 passengers if needed)

6. Door Safety (dual interlock):
   - If doors not fully closed: Can't move
   - If moving and obstruction detected: Stop + open doors
   - Sensor check every 100ms (redundant)
```

---

### Component 3: Energy Efficiency & Regenerative Braking

#### Energy Consumption Optimization
```
Peak power: 12.5 kW (accelerating up with full load)
Average power: 2-3 kW (mixed operations)

Energy per trip:
- Acceleration work: Force × Distance
- Force = mass × acceleration = 11500 kg × 1 m/sec² = 11.5 kN
- Distance (accel): 8 meters
- Work: 11.5 kN × 8 m = 92 kJ
- Duration: 4 seconds
- Power: 92 kJ / 4 sec = 23 kW (peak during accel)

Regenerative braking (when moving down):
- Potential energy: m × g × h = 11500 kg × 9.8 m/sec² × 30 m = 3.4 MJ
- Convert to electrical: 30-40% efficient = 1-1.4 MJ recovered
- Per trip down: saves 250-350 Wh
- Annual savings (if 50% of trips go down): 2% of energy cost

Limitations:
- Most trips are up (heavy load from lobby)
- Few trips down (empty car)
- Regenerative value: 2-5% of total energy (modest)
```

---

## 7. Scalability & Performance

### Scaling Elevator System

#### Maximum Capacity (Single Control System)
```
Typical limits:
- Max elevators per system: 6 (standard)
- With grouping logic: up to 8 cars
- Beyond 8: Requires separate control system or advanced algorithms

For 30-floor building with 6 elevators:
- Throughput: 27 trips/minute (calculated earlier)
- Peak demand: 10 trips/minute (1.6x comfortable)
- Utilization: 37% (good - not overloaded, not underutilized)

If demand increases to 20 trips/minute:
- Utilization: 74% (approaching limit)
- Average wait: 20-30 seconds (acceptable)
- Add 7th elevator: increase capacity to 32 trips/min

For larger buildings (50+ floors):
- Express elevators: Skip floors 1-10 (fast to upper floors)
- Local elevators: Stop at all floors (lower floors)
- Separate dispatch systems per bank
- Interconnected planning (smart routing)
```

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios Table

| Failure | Detection | Recovery | RTO | Safety |
|---------|-----------|----------|-----|--------|
| **Single car breakdown** | No response to call | Reroute to other cars | Seconds | Safe (car stops, passengers safe) |
| **Motor failure** | Current surge detected | Brake engages, stop | 100ms | Safe (spring brakes lock) |
| **Brake failure** | Pressure sensor drop | Emergency magnetic brake | 200ms | Safe (secondary brake engages) |
| **Power loss** | UPS triggers | Descent to floor 1 on battery | 30 sec | Safe (emergency descent) |
| **Door jam** | Timeout (5 sec) | Back up and retry, or open partially | 10 sec | Safe (car won't move) |
| **Overload** | Weight sensor trigger | Alarm, prevent departure | Seconds | Safe (car doesn't move) |
| **Stuck between floors** | No motion for 30 sec | Attempt next floor or manual override | Minutes | Safe (alarm, phone, breathing) |
| **Emergency stop pressed** | Button signal | Brake engagement, alarm | 100ms | Safe (immediate stop) |

---

## 9. Monitoring & Observability

### Key Metrics Table

| Metric | Type | Alert Threshold | Owner | Action |
|--------|------|-----------------|-------|--------|
| **Average wait time** | Performance | > 30 seconds | Ops | Consider 7th elevator |
| **Car availability** | Availability | < 5/6 (83%) | Maintenance | Schedule service |
| **Door cycle count** | Maintenance | > 2M cycles | Maintenance | Schedule replacement |
| **Response time to call** | Performance | > 60 seconds | Ops | Check algorithm |
| **Overload events** | Safety | > 2 per day | Safety | Investigate cause |
| **Emergency stops** | Safety | > 1 per month | Safety | Investigate pattern |
| **Energy consumption** | Efficiency | > 25 kWh/day | Ops | Check brake function |
| **Brake temperature** | Reliability | > 80°C | Maintenance | Schedule inspection |
| **Door failure rate** | Reliability | > 1% of cycles | Maintenance | Replace door system |

---

## 10. Trade-offs & Alternatives

### Decision Summary Table

| Decision | Choice | Alternatives | Reasoning |
|----------|--------|--------------|-----------|
| **Control System** | Dedicated PLC | Computer-based, SCADA | PLC: safety-critical, proven, reliable |
| **Braking** | Dual (hydraulic + magnetic) | Single hydraulic, all-magnetic | Dual: maximum safety redundancy |
| **Speed** | 4 m/sec | 2 m/sec (slow), 6 m/sec (fast) | 4 m/sec: balance of speed and comfort |
| **Acceleration** | 1 m/sec² | 0.5 (slow), 1.5 (aggressive) | 1 m/sec²: comfort + efficiency balance |
| **Scheduling** | Weighted scoring | SCAN, Destination-based | Scoring: good for mixed traffic |
| **Power Supply** | Electric motor with VFD | Hydraulic, Traction ropes | Electric: clean, efficient, proven |
| **Position Sensing** | Inductive sensors | Encoders, floor markings | Inductive: reliable, fail-safe |

---

## 11. Summary

An elevator control system is a real-time, safety-critical system that transports thousands of people daily while maintaining 99.99% availability and perfect safety. This design for a 30-floor, 6-car building manages 2M+ daily calls using intelligent scheduling algorithms to minimize wait time (avg 10-12 seconds) and energy consumption. Dual-redundant braking systems, failsafe architecture, and multiple safety interlocks ensure that no elevator can drop mid-shaft or malfunction without immediate isolation. The system processes 27+ elevator trips per minute, consumes 21.5 kWh daily with regenerative braking, and logs all operations for maintenance predictive analytics. By combining PLC-based real-time control with cloud-based remote monitoring, the design enables technicians to diagnose issues before service calls are needed, minimizing downtime and maximizing passenger safety and convenience.

---

## 12. References

- [ASME A17.1 - Safety Code for Elevators (Elevator Standard)](https://www.asme.org/products/codes-standards/a17.1-a17.2-18-safety-code-elevators-and-escalators)
- [ISO 4190 - Elevator Mechanical Design](https://www.iso.org/standard/73887.html)
- [Otis Elevator Company - Technical Documentation](https://www.otis.com/)
- [Schindler Elevator Systems - Design Principles](https://www.schindler.com/)
- [IEC 61508 - Functional Safety of Electrical/Electronic Systems](https://www.iec.ch/)
- [Real-time Control Systems (Embedded Systems Design)](https://www.embedded.com/)
- [Elevator Traffic Analysis and Simulation](https://www.elevators.eu/)
