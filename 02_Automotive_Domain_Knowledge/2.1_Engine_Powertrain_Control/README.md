# 2.1 Engine/Powertrain Control (ICE)

Engine Control Units (ECUs) manage internal combustion engines by reading sensors and controlling actuators to optimize performance, fuel efficiency, and emissions.

## 📋 Contents

### 1. Sensors

#### CPS (Crankshaft Position Sensor)
- **Purpose**: Determine engine speed (RPM) and crankshaft position
- **Types**:
  - Hall effect sensor
  - Inductive (magnetic pickup) sensor
  - Optical sensor
- **Function**:
  - Detects teeth on crankshaft reluctor wheel
  - Missing tooth pattern for TDC (Top Dead Center) reference
  - Example: 60-2 wheel (58 teeth with 2 missing)
- **Critical for**:
  - Ignition timing
  - Fuel injection timing
  - Engine synchronization

#### Knock Sensor
- **Purpose**: Detect engine knock (detonation)
- **Working Principle**:
  - Piezoelectric sensor detects vibrations
  - Frequency range: 5-15 kHz (knock-specific frequencies)
- **ECU Response**:
  - Retard ignition timing
  - Enrich air-fuel mixture
  - Reduce boost pressure (turbocharged engines)
- **Placement**: On engine block near combustion chambers

#### O2 Sensor (Oxygen Sensor)
- **Purpose**: Measure oxygen content in exhaust gas
- **Types**:
  - **Narrowband (Zirconia)**: Stoichiometric detection (λ = 1)
  - **Wideband (AFR sensor)**: Wide range air-fuel ratio measurement
- **Function**:
  - Closed-loop fuel control
  - Lambda control (λ = actual AFR / stoichiometric AFR)
  - Target: λ = 1.0 for three-way catalyst efficiency
- **Locations**:
  - Upstream (pre-catalyst): Primary feedback
  - Downstream (post-catalyst): Catalyst monitoring

#### MAF (Mass Air Flow) Sensor
- **Purpose**: Measure mass of air entering engine
- **Types**:
  - Hot-wire sensor
  - Hot-film sensor
  - Vane meter (older vehicles)
- **Function**:
  - Primary input for fuel calculation
  - Formula: Fuel mass = Air mass / Target AFR
- **Alternative**: MAP (Manifold Absolute Pressure) + IAT (Intake Air Temperature) for speed-density systems

#### Additional Sensors
- **TPS (Throttle Position Sensor)**: Throttle valve angle
- **CTS (Coolant Temperature Sensor)**: Engine temperature
- **IAT (Intake Air Temperature)**: Air density compensation
- **MAP (Manifold Absolute Pressure)**: Load calculation
- **CMP (Camshaft Position Sensor)**: Valve timing, cylinder identification

### 2. Actuators

#### Fuel Injectors
- **Purpose**: Deliver precise fuel quantity
- **Types**:
  - Port Fuel Injection (PFI/MPI)
  - Direct Injection (GDI/DI)
- **Control**:
  - Pulse-width modulation (injection duration)
  - Timing relative to crankshaft position
  - Multi-injection strategies (pilot, main, post)
- **Formula**:
  ```
  Injection time = (Air mass × Lambda) / (Fuel pressure × Injector flow rate)
  ```

#### Spark Plugs (Ignition System)
- **Purpose**: Ignite air-fuel mixture
- **Types**:
  - Coil-on-Plug (COP): Individual coil per cylinder
  - Distributor (older systems)
  - Wasted spark (pairs of cylinders)
- **Control Parameters**:
  - Ignition timing (degrees BTDC - Before Top Dead Center)
  - Dwell time (coil charging duration)
  - Advance/retard based on load and speed
- **Timing Optimization**:
  - Base timing from lookup table (RPM vs Load)
  - Knock-based adaptation
  - Cold start advancement

#### Electronic Throttle Control (Drive-by-Wire)
- **Purpose**: Control airflow into engine
- **Components**:
  - Throttle motor (DC or stepper motor)
  - Dual throttle position sensors (redundancy)
  - Limp-home spring mechanism
- **Control Strategy**:
  - PID control for smooth response
  - Pedal position interpretation
  - Traction control intervention
  - Cruise control integration
- **Safety**:
  - Dual sensor plausibility check
  - Default spring-return position
  - ASIL-D rated (ISO 26262)

#### Additional Actuators
- **EGR Valve (Exhaust Gas Recirculation)**: NOx reduction
- **VVT (Variable Valve Timing)**: Optimize valve timing
- **Turbo Wastegate/VGT**: Boost pressure control
- **Purge Valve**: Evaporative emissions control

### 3. Control Strategies

#### Air-Fuel Ratio Control
- **Stoichiometric Combustion**:
  - Gasoline: AFR = 14.7:1 (λ = 1.0)
  - Lambda control for catalyst efficiency
  
- **Open-Loop vs Closed-Loop**:
  - **Open-loop**: Cold start, WOT (Wide Open Throttle), sensor failures
  - **Closed-loop**: Normal operation with O2 sensor feedback

- **Control Algorithm**:
  ```
  Target AFR → Fuel calculation → Injection → Combustion → O2 sensor
                     ↑                                      ↓
                     └────────── Feedback correction ───────┘
  ```

- **Rich/Lean Strategies**:
  - Rich (λ < 1.0): Maximum power, cold start, catalyst warmup
  - Lean (λ > 1.0): Fuel economy (lean-burn engines)
  - Stoichiometric (λ = 1.0): Emissions compliance

#### Ignition Timing Control
- **Base Timing**:
  - 3D map: RPM vs Load (MAP or MAF)
  - Typical range: 10-40° BTDC

- **Timing Adjustments**:
  - Knock retard: -5 to -10° on knock detection
  - Cold start advance: +2 to +5°
  - Altitude compensation
  - Fuel quality adaptation

- **MBT (Minimum spark advance for Best Torque)**:
  - Optimal timing for maximum torque
  - Borderline knock region

### 4. Emission Control (OBD-II Regulations)

#### OBD-II (On-Board Diagnostics)
- **Mandatory Monitoring**:
  - Catalyst efficiency
  - O2 sensors
  - Evaporative system
  - EGR system
  - Misfire detection

- **Readiness Monitors**:
  - I/M readiness flags
  - Drive cycle requirements
  - Continuous vs non-continuous monitors

- **Diagnostic Trouble Codes (DTCs)**:
  - Format: P0XXX (powertrain), P2XXX, P3XXX
  - Example: P0171 (System Too Lean, Bank 1)
  - Stored vs Pending vs Permanent codes

#### Emission Standards
- **EPA (USA)**: Tier 3, LEV III
- **EURO (Europe)**: Euro 6d-ISC-FCM
- **China 6**

#### Three-Way Catalyst
- **Function**: Convert HC, CO, NOx to H2O, CO2, N2
- **Operating Window**: λ = 0.99 - 1.01 (narrow range!)
- **Monitoring**: Downstream O2 sensor activity

#### Misfire Detection
- **Methods**:
  - Crankshaft acceleration analysis
  - Cylinder-specific speed drop detection
  - Ion sensing (advanced)
- **Threshold**: ~2% misfire rate triggers MIL (Malfunction Indicator Lamp)

## 🔑 Key Concepts

- **Lambda (λ)**: Actual AFR / Stoichiometric AFR
- **BTDC**: Before Top Dead Center (ignition timing reference)
- **Stoichiometric**: Chemically correct air-fuel ratio (14.7:1 for gasoline)
- **MBT**: Minimum spark advance for Best Torque
- **OBD-II**: On-Board Diagnostics generation 2 (emissions monitoring)

## 💡 Practical Examples

### Example 1: Fuel Injection Calculation
```c
/* Calculate injection pulse width */
float airMass = ReadMAF();          // kg/h
float targetLambda = 1.0;           // Stoichiometric
float stoichAFR = 14.7;
float fuelMass = airMass / (targetLambda * stoichAFR);

/* O2 sensor feedback correction */
float o2Correction = GetLambdaCorrection();  // ±15%
fuelMass *= o2Correction;

/* Convert to injection time */
float injectionTime_ms = fuelMass / (fuelPressure * injectorFlowRate);
SetInjectorPulseWidth(injectionTime_ms);
```

### Example 2: Knock Detection and Response
```c
void KnockControlTask(void)
{
    if (KnockDetected())
    {
        /* Retard timing by 2° per knock event */
        ignitionRetard += 2.0;
        
        /* Limit maximum retard */
        if (ignitionRetard > MAX_RETARD)
            ignitionRetard = MAX_RETARD;
    }
    else
    {
        /* Slowly advance back to optimal timing */
        ignitionRetard -= 0.1;  // 0.1° per cycle
        if (ignitionRetard < 0)
            ignitionRetard = 0;
    }
    
    float baseIgnition = LookupIgnitionMap(rpm, load);
    float finalIgnition = baseIgnition - ignitionRetard;
    SetIgnitionTiming(finalIgnition);
}
```

### Example 3: Electronic Throttle Control
```c
/* Dual-sensor throttle position monitoring (ASIL-D) */
float tps1 = ReadThrottlePositionSensor1();
float tps2 = ReadThrottlePositionSensor2();

if (fabs(tps1 - tps2) > PLAUSIBILITY_THRESHOLD)
{
    /* Sensor disagreement - enter safe state */
    SetDTC(P2135_TPS_CORRELATION);
    EnterLimpHome();
}
else
{
    /* PID control for throttle motor */
    float targetAngle = GetPedalPosition() * MAX_THROTTLE_ANGLE;
    float currentAngle = (tps1 + tps2) / 2.0;
    float error = targetAngle - currentAngle;
    
    float pwm = PID_Control(error, Kp, Ki, Kd);
    SetThrottleMotorPWM(pwm);
}
```

## 📚 References

- SAE J1979 (OBD-II Diagnostic Connector)
- ISO 15031 (OBD Communication Standards)
- EPA Emission Regulations
- Bosch Automotive Handbook
- Engine Management Systems (Robert Bosch GmbH)

## 🎯 Study Goals

- [ ] Understand sensor working principles and ECU inputs
- [ ] Explain closed-loop lambda control
- [ ] Calculate fuel injection timing and quantity
- [ ] Design ignition timing maps
- [ ] Implement knock detection and response
- [ ] Understand OBD-II monitoring requirements
- [ ] Diagnose common powertrain DTCs
