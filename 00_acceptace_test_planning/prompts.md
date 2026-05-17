# Prompts Used to Generate UAT Plan for System 2: Camera + Radar ADAS

This file documents every prompt used during the AI-assisted UAT planning process, in the order they were applied.

---

## Phase 1 – Stakeholder Role-Play Interviews

### Prompt 1 – Daily Commuter Persona

> You are a daily commuter who drives 60 km each way on a German Autobahn. You are considering buying a car equipped with a Camera + Radar ADAS (adaptive cruise control, blind-spot detection, automated emergency braking). I will ask you questions to elicit your needs. Stay in character. First, describe your top 5 pain points with driving today, specifically in stop-and-go traffic and at highway speeds.

**Purpose:** Elicit realistic user pain points that translate into functional requirements for ACC and AEB.

---

### Prompt 2 – Elderly Driver Persona

> You are a 72-year-old retired teacher who still drives independently. You are concerned about safety and are evaluating a Camera + Radar ADAS vehicle. Describe your top 3 concerns about blind-spot warnings and automatic braking. Be specific about what would make you trust or distrust the system.

**Purpose:** Surface usability and trust requirements for the HMI (warnings, alerts, false alarms).

---

### Prompt 3 – Fleet Manager Persona

> You are a fleet manager responsible for 200 company vehicles, all potentially equipped with Camera + Radar ADAS. Your priorities are uptime, maintenance cost, and liability. What are your top 5 requirements for the ADAS system from an operational and data-logging perspective?

**Purpose:** Derive non-functional requirements (availability, logging, false positive rate).

---

### Prompt 4 – Safety Engineer Persona

> You are a functional safety engineer (ISO 26262 background) reviewing the Camera + Radar ADAS system. Identify the top 5 failure modes you would want acceptance tests to cover, especially around sensor degradation, fault notification, and nuisance braking.

**Purpose:** Identify edge cases and sensor-degradation scenarios (Scenarios 4.1, 4.2, and the Edge Cases section).

---

### Prompt 5 – Adverse-Weather Driver Persona

> You live in a region with frequent heavy rain and occasional snow. You own a Camera + Radar ADAS vehicle. Describe how you expect the system to behave when visibility is poor, and what information you need from the dashboard to feel confident.

**Purpose:** Elicit requirements for sensor-fusion fallback behaviour and HMI messaging in degraded conditions.

---

## Phase 2 – Needs to SMART Requirements

### Prompt 6 – Converting Pain Points to Acceptance Criteria

> Here are raw user needs collected from stakeholder interviews for a Camera + Radar ADAS system:
> 1. The ACC should keep a safe distance without hunting (oscillating speed).
> 2. Blind-spot warnings must not cry wolf — too many false alarms erode trust.
> 3. Emergency braking must not trigger under highway overpasses.
> 4. The system should tell me clearly when a sensor is broken.
> 5. I need the car to automatically stop in traffic and restart without me pressing anything.
>
> Transform these needs into SMART (Specific, Measurable, Achievable, Relevant, Time-bound) acceptance criteria. Use the format: "Given / When / Then" where applicable. Include at least one non-functional criterion per need.

**Purpose:** Convert free-form needs into testable Gherkin-style scenarios.

---

### Prompt 7 – Edge Case Identification

> Given a Camera + Radar ADAS system with adaptive cruise control, blind-spot detection, and automated emergency braking, identify 6 edge cases that are commonly missed in standard testing but could cause safety-critical failures or severe user trust issues. For each edge case, provide a one-line test description.

**Purpose:** Populate the Edge Cases section of the UAT plan.

---

## Phase 3 – Scenario Structuring and Refinement

### Prompt 8 – Gherkin Formatting

> Take the following plain-English test scenario and rewrite it as a formal Gherkin scenario (Given/When/Then format) suitable for a UAT document:
>
> "When a car in front slows down, the ACC-equipped vehicle should slow down too, and it should not get too close."

**Purpose:** Ensure consistent Gherkin syntax across all scenarios.

---

### Prompt 9 – Non-Functional Requirements Table

> I am writing a UAT plan for a Camera + Radar ADAS system. Generate a table of non-functional acceptance criteria covering: end-to-end latency, system availability, false positive rate for emergency braking, sensor fusion integrity, HMI legibility in sunlight, and data logging retention. For each criterion, give a specific measurable threshold.

**Purpose:** Build the Non-Functional Acceptance Criteria table.

---

### Prompt 10 – Pass/Fail Definition

> For a UAT session covering a safety-relevant automotive system (Camera + Radar ADAS), define a clear pass/fail policy that distinguishes mandatory from optional scenarios, and specifies what constitutes a safety-critical failure.

**Purpose:** Write the final Pass/Fail Definition section.

---

## Prompting Best Practices Observed

| Practice | Example Applied |
|----------|----------------|
| **Role-play with constraints** | Gave each persona a specific context (age, job, region) to get realistic, constrained answers |
| **Ask for numbered lists** | "Top 5 pain points" forces ranked, concrete output |
| **Provide raw input for transformation** | Pasting raw needs into Prompt 6 ensures the AI works from real interview data, not generic placeholders |
| **Request format explicitly** | "Use Given/When/Then format" (Prompts 6, 8) avoids ambiguous prose |
| **Separate concerns** | Functional scenarios and non-functional criteria were generated in separate prompts to avoid mixed output |
| **Iterate with a reviewer persona** | The Safety Engineer persona (Prompt 4) acted as an adversarial reviewer, surfacing gaps |
