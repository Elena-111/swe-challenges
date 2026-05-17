# AI-Assisted UAT Planning for an ADAS System — A Practical Walkthrough

*How I used AI role-play and prompt engineering to turn a three-paragraph system description into a full acceptance test plan in under two hours.*

---

## The Challenge

I was handed a one-page description of three Advanced Driver Assistance Systems (ADAS) and asked to produce a complete User Acceptance Test (UAT) plan for one of them. I chose **System 2: Camera + Radar ADAS** — a vehicle equipped with four cameras and two radar sensors, fused by a single ECU to deliver adaptive cruise control (ACC), blind-spot detection (BSD), and automated emergency braking (AEB).

The catch: there were no pre-existing requirements documents, no product owner available for interviews, and no existing test suite. Just three paragraphs of high-level system description.

This is exactly the situation where AI shines as a co-pilot.

---

## Step 1: Understand the System, Not Just the Description

Before jumping into test scenarios, I spent time reading the system description carefully and mapping the components mentally:

- **Inputs:** 4 cameras (360° coverage) + 1 front radar + 1 rear radar
- **Processing:** ADAS ECU with sensor fusion
- **Outputs:** Driving trajectories → actuators (steering, brake, throttle)
- **Features:** ACC, BSD, AEB

The key insight is that sensor fusion — cameras for visual richness, radar for speed/distance in poor conditions — is both the system's strength *and* its most interesting failure surface. Any good UAT plan has to exercise both normal operation and the boundaries where one sensor degrades.

---

## Step 2: Role-Play Stakeholder Interviews

Rather than inventing requirements from thin air, I used AI to simulate stakeholder interviews. The technique is simple but powerful: you give the AI a persona, a context, and ask it to voice pain points *in character*.

I ran five personas:

| Persona | Key Concern Surfaced |
|---------|---------------------|
| Daily commuter (Autobahn) | ACC oscillation, stop-and-go auto-resume |
| Elderly driver | Trust in warnings; too many alerts = tuned out |
| Fleet manager | Uptime, event logging, false positive cost |
| Safety engineer (ISO 26262) | Fault notification, sensor degradation, nuisance braking |
| Adverse-weather driver | Sensor fallback, HMI messaging when impaired |

The elderly driver persona was the most surprising. The immediate instinct in ADAS testing is to focus on *detection performance*, but this user reminded me that **trust calibration** matters just as much: a system with 98 % true-positive rate but a 5 % false-positive rate will be switched off by users who feel it cried wolf too often.

**Prompt pattern that worked well:**
```
You are a [persona with specific constraints]. I will ask questions to
elicit your needs. Stay in character. First, describe your top 5 pain
points with [topic]. Be specific.
```

The "top 5" constraint forces ranked, concrete output instead of vague generalisations.

---

## Step 3: Transform Needs into SMART Criteria

Raw interview outputs are messy. An AI-assisted transformation prompt turned them into structured, testable criteria. The key was to feed the *actual raw text* from the previous step into the next prompt — rather than asking the AI to invent needs from scratch.

Example transformation:

**Raw need (from commuter role-play):**
> "The ACC should keep a safe distance without hunting — I hate when the car keeps speeding up and slowing down."

**SMART criterion (after prompt 6):**
> *Given* ACC is active following a lead vehicle at constant 80 km/h, *When* the system reaches steady-state following, *Then* speed oscillation shall not exceed ±3 km/h within any 10-second window.

The measurable threshold (`±3 km/h`, `10-second window`) is what transforms a complaint into a test case. The AI suggested these numbers based on common automotive standards; I validated them against ISO 15622 (ACC) expectations.

---

## Step 4: Draft Gherkin Scenarios

I used Gherkin (Given/When/Then) format throughout — not because it is mandatory, but because it forces precision. It is impossible to write a syntactically valid Gherkin scenario without specifying:

1. **Preconditions** — what state the system is in
2. **Trigger** — what event happens
3. **Expected outcome** — what the system must do, and to what measurable degree

The AI was used as a drafting assistant here: I described the scenario in plain English and asked it to render it in Gherkin, then I reviewed and corrected the thresholds.

For example, the AEB pedestrian scenario required me to override the AI's initial latency suggestion (it proposed 1 second; 600 ms is more appropriate for urban AEB per Euro NCAP protocols).

**Lesson:** AI is a fast drafter, not the final authority. Domain knowledge is still required to validate numbers.

---

## Step 5: Identify Edge Cases Systematically

This is where the Safety Engineer persona paid dividends. Rather than relying on intuition, I prompted:

> "Given a Camera + Radar ADAS, identify 6 edge cases commonly missed in standard testing that could cause safety-critical failures."

The AI returned a structured list covering:
- Tunnel entry (sudden illumination change stresses cameras)
- Heavy snow (partial radar attenuation)
- Close-range cut-in (< 10 m; minimal TTC margin)
- Emergency vehicle in blind spot
- Multi-target blind spot
- Cold-start sensor warm-up

Several of these — especially the tunnel entry and cold-start scenarios — were not on my initial mental list. This is the compound value of role-playing a technically adversarial persona.

---

## Step 6: Define Non-Functional Criteria and Pass/Fail Policy

Non-functional requirements are often the first thing dropped from UAT plans under time pressure. I generated them with a single structured prompt requesting specific, measurable thresholds for latency, availability, false positive rate, and logging retention.

The most important outcome of this step was the **Pass/Fail Policy**. A UAT plan without an explicit pass/fail definition is just a collection of test ideas. I defined:

- **Mandatory scenarios** (safety-critical): zero tolerance — any single failure = overall test failure
- **Optional scenarios**: ≥ 90 % pass rate required
- **Safety-critical disqualifiers**: unexpected autonomous braking, missed AEB trigger, incorrect feature disabling

---

## Reflections on Using AI as a UAT Co-pilot

### What worked extremely well

- **Persona-based interviews** surface needs that document-reading does not. The AI stays in character and adds context-appropriate constraints, producing more realistic input than most template-based elicitation.
- **Transformation prompts** (raw needs → SMART criteria) are fast and structurally sound. They produce a good first draft that a human expert can validate in minutes.
- **Edge case generation** is where AI adds the most unique value — it has been trained on far more failure mode analyses than any individual engineer has read.

### What required human oversight

- **Threshold validation:** Numbers like "500 ms detection latency" or "1.8 s following gap" need to be cross-checked against automotive standards (ISO 15622, Euro NCAP protocols). AI suggestions here are a starting point, not the answer.
- **Scope discipline:** AI tends to add features and scenarios beyond the system's actual specification. I had to prune scenarios that implicitly assumed LiDAR (a System 3 feature).
- **Ambiguity resolution:** The system description doesn't specify ECU processing speed or sensor fusion algorithm. The AI sometimes made optimistic assumptions; these were flagged and softened to "shall" language with explicit test conditions.

### Recommended prompt workflow (reproducible)

1. **Persona prompts** → raw needs
2. **Transformation prompt** (raw needs → SMART criteria) → structured requirements
3. **Gherkin prompt** per scenario → formatted test cases
4. **Edge case prompt** with adversarial persona → test gaps
5. **Non-functional prompt** with explicit metric categories → NFR table
6. **Pass/fail policy prompt** → governance section

Total elapsed time for this UAT plan: approximately 90 minutes including review.

---

## Conclusion

AI-assisted UAT planning is not about removing human judgment — it is about *front-loading* the divergent thinking (what could go wrong? who cares about what?) so the human expert can focus on *convergent* work (are these thresholds correct? does this match the spec?).

For System 2's Camera + Radar ADAS, the result is a UAT plan covering 12 Gherkin scenarios across four features, 6 edge cases, a non-functional criteria table, and a clear pass/fail policy — all grounded in stakeholder needs elicited through structured AI role-play.

The next step would be mapping these scenarios to a test execution environment (e.g., a closed-track test, a hardware-in-the-loop simulation, or a software simulation of the radar/camera feeds) and assigning each scenario to a responsible test engineer. The hard thinking, however, is already done.

---

*Deliverables produced:*
- `uat_plan.md` — Full UAT plan with Gherkin scenarios, edge cases, and pass/fail criteria
- `prompts.md` — All prompts used, with purpose annotations
- `write-up.md` — This document
