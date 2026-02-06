# 1.5 Safety Standards

Functional safety is critical in automotive systems to prevent harm caused by malfunctioning electronics. ISO 26262 is the international standard for functional safety in road vehicles.

## 📋 Contents

### 1. ISO 26262 (Automotive Functional Safety)

**ISO 26262** is derived from IEC 61508 and specifically addresses electrical/electronic systems in road vehicles.

#### Safety Lifecycle & V-Model

The ISO 26262 safety lifecycle follows a V-Model approach:

```
Concept Phase               →   Vehicle Integration & Testing
    ↓                                      ↑
System Level               →   System Integration & Testing
    ↓                                      ↑
Hardware Level             →   Hardware Integration & Testing
    ↓                                      ↑
Software Level             →   Software Integration & Testing
    ↓                                      ↑
Software Unit Design       →   Software Unit Testing
```

**Phases:**
1. **Concept Phase**: Hazard analysis, safety goals
2. **Product Development (System, Hardware, Software)**
3. **Production and Operation**
4. **Decommissioning**

#### ASIL Levels (A, B, C, D) & Decomposition

**ASIL** (Automotive Safety Integrity Level) represents the risk classification.

- **ASIL Determination**
  - **Severity (S)**: S0, S1, S2, S3 (no injury to life-threatening)
  - **Exposure (E)**: E0, E1, E2, E3, E4 (very rare to frequent)
  - **Controllability (C)**: C0, C1, C2, C3 (easily controllable to difficult to control)
  
  ASIL = f(Severity, Exposure, Controllability)

- **ASIL Levels**
  - **QM** (Quality Management): No ASIL required
  - **ASIL A**: Lowest safety requirements
  - **ASIL B**: Moderate safety requirements
  - **ASIL C**: High safety requirements
  - **ASIL D**: Highest safety requirements (most stringent)

- **ASIL Decomposition**
  - Split single ASIL requirement into lower ASILs
  - Example: ASIL D → ASIL B(D) + ASIL B(D)
  - Requirements:
    - Elements must be independent (no common cause failures)
    - Both elements must fail for hazard to occur
    - Reduces development cost while maintaining safety

#### HARA (Hazard Analysis and Risk Assessment)

**HARA** identifies hazards and assesses associated risks.

**Process:**
1. **Item Definition**
   - Describe system/function
   - Define interfaces and dependencies
   - Identify operating modes

2. **Situation Analysis**
   - Identify operational situations
   - Driving scenarios (highway, urban, parking)
   - Environmental conditions

3. **Hazard Identification**
   - Malfunctioning behavior
   - Example: "Unintended acceleration," "Brake failure"

4. **Risk Assessment**
   - Classify Severity, Exposure, Controllability
   - Determine ASIL level

5. **Safety Goal Definition**
   - Top-level safety requirement
   - Allocated ASIL level

**Example:**
```
Hazard: Unintended brake actuation at high speed
Severity: S3 (severe/life-threatening injury)
Exposure: E4 (high probability - highway driving)
Controllability: C2 (normally controllable)
Result: ASIL D

Safety Goal: "Prevent unintended brake actuation" (ASIL D)
```

#### Safety Goal & Functional Safety Requirement (FSR)

- **Safety Goal**
  - Top-level requirement from HARA
  - Associated with ASIL level
  - Example: "The system shall prevent unintended acceleration" (ASIL D)

- **Functional Safety Concept**
  - Derives Functional Safety Requirements (FSRs) from safety goals
  - System-level architecture decisions
  - Allocation to architectural elements

- **Functional Safety Requirement (FSR)**
  - Specific requirements to achieve safety goals
  - Example: "Throttle position shall be monitored by independent sensor" (ASIL D)

- **Technical Safety Concept**
  - Hardware and software safety requirements
  - Safety mechanisms specification

#### Hardware Safety Mechanisms (Lockstep, ECC)

- **Lockstep CPUs**
  - Dual-core execution with comparison
  - Cores execute identical instructions
  - Comparator detects discrepancies
  - Used in ASIL D applications
  - Example: Infineon AURIX TC3xx

- **ECC (Error Correcting Code)**
  - Detects and corrects memory errors
  - SECDED (Single Error Correction, Double Error Detection)
  - Applied to RAM, Flash, cache
  - Mandatory for ASIL C/D

- **Watchdog Timers**
  - External watchdog (independent oscillator)
  - Window watchdog (too early/too late detection)
  - Question-answer watchdog (logical monitoring)

- **CRC (Cyclic Redundancy Check)**
  - Data integrity verification
  - Applied to communication messages
  - Flash memory verification

- **MPU (Memory Protection Unit)**
  - Prevents unauthorized memory access
  - Stack overflow detection
  - ASIL B/C/D requirement

- **Redundancy**
  - Dual-channel inputs (e.g., dual throttle position sensors)
  - Voting mechanisms (2oo3: 2 out of 3)
  - Fail-safe/fail-operational modes

#### FMEDA (Failure Modes, Effects, and Diagnostic Analysis)

**FMEDA** quantifies hardware reliability and diagnostic coverage.

- **Purpose**
  - Calculate hardware metrics for ISO 26262 compliance
  - Identify failure modes and their effects
  - Evaluate diagnostic coverage

- **Key Metrics**
  - **λ (Lambda)**: Failure rate (failures per hour)
  - **PMHF (Probabilistic Metric for random Hardware Failures)**
    - Target: < 10 FIT (Failures In Time) for ASIL D
  - **LFM (Latent Fault Metric)**
  - **SPFM (Single-Point Fault Metric)**
  - **DC (Diagnostic Coverage)**: Percentage of faults detected

- **Failure Classifications**
  - **Single-Point Fault**: Directly causes safety goal violation
  - **Residual Fault**: Undetected by safety mechanism
  - **Dual-Point Fault**: Requires second fault to violate safety goal
  - **Safe Fault**: Cannot lead to safety goal violation

- **Analysis Steps**
  1. Identify all hardware components
  2. List potential failure modes per component
  3. Determine failure rates (from data sheets or standards)
  4. Classify faults (single-point, residual, dual-point, safe)
  5. Calculate diagnostic coverage for each failure mode
  6. Compute SPFM, LFM, PMHF metrics
  7. Verify compliance with ISO 26262 targets

**Example:**
```
Component: Throttle Position Sensor
Failure Mode: Sensor stuck at 50%
Failure Rate: 100 FIT
Classification: Single-Point Fault
Diagnostic: Plausibility check with second sensor (DC = 99%)
Residual: 1 FIT (undetected)
```

### 2. Safety Analysis Methods

#### FMEA (Failure Mode and Effects Analysis) - Vehicle Context

**FMEA** is a systematic approach to identify potential failures and their impacts.

- **Types**
  - **Design FMEA (DFMEA)**: System/component design
  - **Process FMEA (PFMEA)**: Manufacturing process

- **FMEA Table Columns**
  - Item / Function
  - Potential Failure Mode
  - Potential Effects of Failure
  - Severity (S): 1-10
  - Potential Causes
  - Occurrence (O): 1-10
  - Current Controls (Detection)
  - Detection (D): 1-10
  - **RPN (Risk Priority Number)** = S × O × D
  - Recommended Actions

- **Automotive Example:**
  ```
  Item: Electronic Throttle Control
  Failure Mode: Throttle stuck open
  Effect: Unintended acceleration → Severity = 10
  Cause: Mechanical jam → Occurrence = 3
  Detection: Dual sensor plausibility check → Detection = 2
  RPN = 10 × 3 × 2 = 60
  Action: Add independent throttle return spring
  ```

- **Relationship to ISO 26262**
  - FMEA supports hazard identification
  - RPN helps prioritize safety measures
  - Not a replacement for HARA

#### FTA (Fault Tree Analysis) - Vehicle Context

**FTA** is a top-down, deductive analysis technique using Boolean logic.

- **Purpose**
  - Identify combinations of faults leading to hazardous event
  - Calculate probability of top event
  - Identify single points of failure

- **FTA Symbols**
  - **Top Event**: Hazardous event (e.g., "Brake failure")
  - **AND Gate**: All inputs must occur
  - **OR Gate**: Any input can cause output
  - **Basic Event**: Lowest-level fault (component failure)
  - **Intermediate Event**: Result of logical combination

- **Example: Brake Failure**
  ```
           Brake Failure (Top Event)
                  |
             [OR Gate]
            /     |     \
           /      |      \
     Hydraulic  Electronic  Mechanical
      Failure    Failure     Failure
         |          |           |
    [AND Gate] [OR Gate]   [Basic Event]
       / \        /  \
   Pump  Master Sensor ECU
   Fail  Cyl Leak Fail  Fail
  ```

- **Quantitative Analysis**
  - Assign failure rates to basic events
  - Calculate top event probability
  - Compare with safety goals
  - Example: P(top) = 1 - [(1 - P1) × (1 - P2) × ...] for OR gate

- **Cutsets**
  - **Minimal Cut Set**: Smallest combination of events causing top event
  - Single-point failures (one basic event)
  - Dual-point failures (two basic events)

- **Use in ISO 26262**
  - Verify architectural safety measures
  - Confirm hardware metrics (PMHF)
  - Support ASIL decomposition justification

## 🔑 Key Concepts

- **ISO 26262**: Functional safety standard for automotive E/E systems
- **ASIL**: Risk classification from QM to ASIL D
- **HARA**: Hazard Analysis and Risk Assessment
- **Safety Goal**: Top-level safety requirement with ASIL
- **FSR**: Functional Safety Requirement derived from safety goals
- **FMEDA**: Quantitative hardware reliability analysis
- **FMEA**: Systematic failure mode identification
- **FTA**: Top-down fault tree analysis

## 💡 Practical Examples

### Example 1: ASIL Determination
```
Function: Adaptive Cruise Control (ACC)
Hazard: Unintended acceleration
Severity: S3 (life-threatening)
Exposure: E4 (frequent highway use)
Controllability: C1 (easily controllable by driver braking)
→ ASIL C
```

### Example 2: Safety Mechanism Implementation
```c
/* Dual-channel sensor reading with plausibility check */
uint16 sensor1 = ReadThrottleSensor1();
uint16 sensor2 = ReadThrottleSensor2();

/* ASIL D requirement: Cross-check */
if (abs(sensor1 - sensor2) > THRESHOLD)
{
    /* Diagnostic trouble code */
    Dem_SetEventStatus(DTC_SENSOR_PLAUSIBILITY, DEM_EVENT_STATUS_FAILED);
    
    /* Safe state: Limp-home mode */
    EnterSafeState();
}
```

### Example 3: Lockstep CPU Check
```c
/* Lockstep cores execute in parallel */
/* Hardware comparator checks output */
void SafetyCriticalFunction(void)
{
    uint32 result_core0 = Calculate();
    uint32 result_core1 = Calculate(); /* Executed on shadow core */
    
    /* Hardware compares results automatically */
    /* If mismatch detected, NMI triggered */
}

/* NMI Handler */
void Lockstep_NMI_Handler(void)
{
    /* Mismatch detected */
    DisableSystem();
    ReportFailure();
}
```

## 📚 References

- ISO 26262:2018 Road Vehicles - Functional Safety (Parts 1-12)
- IEC 61508 Functional Safety of E/E/PE Safety-related Systems
- SAE J3061 Cybersecurity Guidebook for Cyber-Physical Vehicle Systems
- FMEA Handbook (AIAG & VDA)
- NASA Fault Tree Handbook

## 🎯 Study Goals

- [ ] Understand ISO 26262 V-Model and lifecycle
- [ ] Perform ASIL determination for given scenarios
- [ ] Conduct HARA for automotive function
- [ ] Identify hardware safety mechanisms
- [ ] Calculate FMEDA metrics (SPFM, LFM, PMHF)
- [ ] Create FMEA table for automotive component
- [ ] Construct fault tree for hazardous event
- [ ] Design redundant safety architecture
