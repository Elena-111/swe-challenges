# UAT Plan: Camera + Radar ADAS (System 2)

## Scope

This User Acceptance Test (UAT) plan covers **System 2: Camera + Radar ADAS** — a vehicle equipped with four cameras (front-left, front-right, rear-left, rear-right) plus one front radar and one rear radar, all fused by a single ADAS ECU to provide adaptive cruise control, blind-spot detection, and automated emergency braking.

---

## Stakeholder Needs (elicited via AI role-play interviews)

| # | Stakeholder | Core Need |
|---|-------------|-----------|
| 1 | Daily commuter | System reliably keeps safe following distance in stop-and-go traffic |
| 2 | Elderly driver | Clear, non-distracting warnings for blind-spot threats |
| 3 | Fleet manager | System logs events and has high uptime; minimal false positives |
| 4 | Safety engineer | Emergency braking triggers at correct thresholds; no nuisance braking |
| 5 | Adverse-weather driver | System degrades gracefully and informs driver when sensors are impaired |

---

## UAT Scenarios

### Feature 1: Adaptive Cruise Control (ACC) with Radar Enhancement

---

#### Scenario 1.1 – ACC Maintains Target Speed on Open Road

**User Story:** As a commuter, I want the vehicle to maintain my set speed so that I don't have to manage the throttle manually on the highway.

```gherkin
Given the driver has set ACC to 120 km/h
  And the road ahead is clear of obstacles for at least 200 m
When the vehicle is cruising on a straight, dry motorway
Then the vehicle shall maintain 120 km/h (±2 km/h) continuously
  And no braking or acceleration event shall exceed 0.1 g without a detected obstacle
```

**Success Criteria:**
- Speed deviation ≤ ±2 km/h from set speed in steady state
- Throttle modulation smooth; no oscillation > 0.05 g within any 5-second window

---

#### Scenario 1.2 – ACC Decelerates for Slower Lead Vehicle

```gherkin
Given ACC is active at 100 km/h
  And a lead vehicle travelling at 60 km/h enters the lane 80 m ahead
When the radar detects the lead vehicle's relative speed
Then the system shall begin decelerating within 500 ms of detection
  And shall reduce speed to match the lead vehicle (60 ±3 km/h) while maintaining the set time gap (default 1.8 s)
  And shall not undershoot the lead vehicle's speed by more than 5 km/h
```

**Success Criteria:**
- Detection-to-deceleration latency ≤ 500 ms
- Achieved following gap: 1.8 s ± 0.3 s after speed matching

---

#### Scenario 1.3 – ACC Resumes Speed After Lead Vehicle Changes Lane

```gherkin
Given ACC is active and vehicle is following a lead vehicle at 80 km/h
When the lead vehicle changes lane and the lane ahead is clear
Then the vehicle shall resume acceleration toward the set speed within 2 s
  And acceleration shall not exceed 0.2 g
```

---

#### Scenario 1.4 – ACC in Stop-and-Go Traffic (< 10 km/h)

```gherkin
Given ACC is active in a traffic jam
  And lead vehicle repeatedly stops and moves
When the lead vehicle stops completely
Then the ego vehicle shall come to a full stop within the set time gap
  And when the lead vehicle moves again within 3 s, the ego vehicle shall resume automatically
  And when the lead vehicle moves again after > 3 s, the driver must confirm resumption
```

**Success Criteria:**
- Full stop achieved without collision in 100 consecutive stop-and-go cycles
- Zero false auto-resumptions after the 3-second timeout

---

### Feature 2: Blind-Spot Detection (BSD)

---

#### Scenario 2.1 – BSD Warning When Vehicle Enters Blind Spot

```gherkin
Given the vehicle is travelling at 90 km/h on a three-lane motorway
  And BSD is enabled
When a vehicle enters the rear-left or rear-right detection zone
Then the corresponding side-mirror indicator shall illuminate within 200 ms
  And an audible tone shall sound if the driver activates the turn signal toward that side
```

**Success Criteria:**
- Warning onset latency ≤ 200 ms after zone entry (radar confirmation)
- True positive rate ≥ 98 % in 50 controlled test runs per side
- False positive rate ≤ 2 % (no warning when zone is empty)

---

#### Scenario 2.2 – BSD Active in Rain (Adverse Weather)

```gherkin
Given rainfall at 40 mm/h (moderate rain) and reduced camera visibility
  And a vehicle is present in the blind spot
When the ADAS ECU fuses degraded camera data with radar data
Then BSD shall still issue the correct warning
  And the HMI shall display a "Sensor-assisted mode" notice if camera contribution drops below threshold
```

**Success Criteria:**
- BSD detection maintained with radar-only fallback
- Driver notified within 5 s when camera contribution is impaired

---

#### Scenario 2.3 – No BSD False Alarm from Roadside Guardrails

```gherkin
Given the vehicle is on a narrow motorway with metal guardrails 0.8 m from the side
When the vehicle passes the guardrail section at 100 km/h
Then no BSD warning shall be triggered
```

**Success Criteria:**
- False alarm rate for static roadside infrastructure ≤ 1 % across 20 test passes

---

### Feature 3: Automated Emergency Braking (AEB)

---

#### Scenario 3.1 – AEB Triggers for Stationary Vehicle

```gherkin
Given the vehicle is travelling at 80 km/h
  And AEB is enabled
When a stationary vehicle is detected 40 m ahead and the driver takes no action
Then AEB shall issue a visual + audible pre-warning at TTC ≤ 2.5 s
  And shall apply full braking autonomously at TTC ≤ 1.5 s
  And the vehicle shall either stop before impact or reduce speed by ≥ 20 km/h before impact
```

**Success Criteria:**
- Pre-warning issued in 100 % of trials (n=20, 40 m, 80 km/h)
- No collision in trials with initial speed ≤ 60 km/h
- Speed reduction ≥ 20 km/h in trials at 80 km/h

---

#### Scenario 3.2 – AEB Triggers for Pedestrian Cut-In

```gherkin
Given the vehicle travels at 40 km/h in an urban zone
  And a pedestrian steps onto the road from the right, 15 m ahead
When cameras detect the pedestrian and radar confirms an object in path
Then AEB pre-warning shall sound within 300 ms of detection
  And braking shall engage within 600 ms
  And vehicle shall stop before reaching the pedestrian's position
```

**Success Criteria:**
- Detection-to-braking latency ≤ 600 ms
- No collision in 10 controlled pedestrian-cut-in tests at 40 km/h

---

#### Scenario 3.3 – No Nuisance AEB Braking for Overhead Structures

```gherkin
Given the vehicle travels at 90 km/h under a highway overpass
When the overpass is detected by radar
Then AEB shall not engage
  And speed shall remain constant (±2 km/h)
```

**Success Criteria:**
- Zero nuisance braking events across 20 overpass pass-throughs

---

### Feature 4: Sensor Health & System Degradation

---

#### Scenario 4.1 – Rear Radar Failure Notification

```gherkin
Given the vehicle is driving normally
When the rear radar becomes unavailable (fault injected)
Then the ADAS ECU shall detect the fault within 2 s
  And display a clear fault warning on the instrument cluster within 3 s
  And automatically disable BSD for the rear zone
  And log the fault event with timestamp
```

**Success Criteria:**
- Fault detection ≤ 2 s
- Driver notification ≤ 3 s
- BSD correctly disabled (no spurious warnings or missed warnings in degraded mode)

---

#### Scenario 4.2 – Camera Occlusion (Mud / Ice)

```gherkin
Given a rear-left camera lens is fully occluded by mud
When the system performs its self-check
Then the ECU shall flag the camera as degraded within 5 s
  And the HMI shall display "Check rear-left camera"
  And ACC and BSD shall continue using the remaining sensors with reduced confidence noted
```

---

## Non-Functional Acceptance Criteria

| Criterion | Requirement |
|-----------|-------------|
| **Latency** | End-to-end perception-to-actuation latency ≤ 100 ms (95th percentile) |
| **Availability** | ADAS system available ≥ 99.5 % of ignition-on time |
| **False Positive Rate** | AEB nuisance activations ≤ 0.1 per 1 000 km driven |
| **Sensor Fusion Integrity** | Disagreement between camera and radar classification logged and resolved within 50 ms |
| **HMI Clarity** | All driver warnings legible in direct sunlight (luminance ≥ 300 cd/m²) |
| **Data Logging** | All ADAS events stored with ≤ 1 ms timestamp resolution; retained for ≥ 30 days |

---

## Edge Cases to Validate

1. **Tunnel entry** – Sudden illumination change affects cameras; radar must compensate
2. **Heavy snow** – Radar signal partially attenuated; system enters degraded mode gracefully
3. **Cut-in at close range (< 10 m)** – AEB must react with minimal time-to-collision margin
4. **Emergency vehicle overtake** – BSD should not suppress lane-change warning toward an approaching ambulance
5. **Multi-target scenario** – Multiple vehicles in blind spot simultaneously; each independently tracked
6. **Sensor warm-up** – System correctly flags "not ready" during first 30 s after cold start

---

## Pass/Fail Definition

A UAT session **passes** if:
- All Mandatory scenarios (1.1, 1.2, 2.1, 3.1, 3.2, 4.1) pass with 0 failures
- Optional scenarios have a pass rate ≥ 90 %
- All non-functional criteria are met
- No safety-critical fault (unexpected braking, missed AEB, incorrect disabling of safety feature) is observed
