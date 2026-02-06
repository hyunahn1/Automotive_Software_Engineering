# 3.2 EV Powertrain Control

Electric vehicle powertrain control involves managing electric motors, inverters, and coordinating regenerative braking for optimal efficiency and performance.

## 📋 Contents

### 1. Motor Control: FOC (Field-Oriented Control) for EV

**FOC** (Field-Oriented Control), also known as vector control, is the most common technique for controlling three-phase AC motors (PMSM, IM) in EVs.

#### Why FOC?

- Decouples torque and flux control (like DC motor)
- High efficiency
- Smooth torque delivery
- Fast dynamic response
- Wide speed range

#### Three-Phase Motor Basics

- **PMSM** (Permanent Magnet Synchronous Motor): Most common in EVs
- **IM** (Induction Motor): Used in Tesla Model 3/Y rear motor
- **Three phases**: U, V, W windings
- **Torque production**: Interaction between stator magnetic field and rotor

#### Clarke and Park Transformations

FOC transforms three-phase currents into a rotating 2D coordinate system.

**1. Clarke Transformation (abc → αβ)**
```
Converts 3-phase (Ia, Ib, Ic) to 2-phase stationary frame (Iα, Iβ)

Iα = Ia
Iβ = (1/√3) × (Ia + 2×Ib)
```

**2. Park Transformation (αβ → dq)**
```
Converts stationary frame (Iα, Iβ) to rotating frame (Id, Iq) using rotor angle θ

Id = Iα×cos(θ) + Iβ×sin(θ)
Iq = -Iα×sin(θ) + Iβ×cos(θ)
```

**In dq frame:**
- **Id**: Flux-producing current (magnetizing)
- **Iq**: Torque-producing current
- **Torque** = Kt × Iq (simplified for PMSM)

#### FOC Control Loop

```
Torque Command → Iq* (reference)
               → Id* = 0 (for PMSM, maximize torque per amp)

PID Controllers:
  Id_error = Id* - Id_measured
  Iq_error = Iq* - Iq_measured
  
  Vd = PI_control(Id_error)
  Vq = PI_control(Iq_error)

Inverse Park Transform (dq → αβ):
  Vα = Vd×cos(θ) - Vq×sin(θ)
  Vβ = Vd×sin(θ) + Vq×cos(θ)

Space Vector PWM (αβ → abc):
  Generate PWM signals for inverter (Ua, Ub, Uc)
```

#### Example FOC Implementation
```c
/* FOC control task (runs at 10-20 kHz) */
void FOC_ControlTask(void)
{
    /* 1. Read motor currents (Ia, Ib, Ic) */
    float Ia = ReadPhaseCurrent(PHASE_A);
    float Ib = ReadPhaseCurrent(PHASE_B);
    float Ic = -(Ia + Ib);  // Ic can be calculated
    
    /* 2. Read rotor position from encoder/resolver */
    float theta = ReadRotorAngle();  // Electrical angle
    
    /* 3. Clarke transformation (abc → αβ) */
    float I_alpha = Ia;
    float I_beta = (1.0 / sqrt(3.0)) * (Ia + 2 * Ib);
    
    /* 4. Park transformation (αβ → dq) */
    float Id = I_alpha * cos(theta) + I_beta * sin(theta);
    float Iq = -I_alpha * sin(theta) + I_beta * cos(theta);
    
    /* 5. Get torque command and convert to Iq reference */
    float torqueCommand = GetTorqueCommand();
    float Iq_ref = torqueCommand / Kt;  // Kt = torque constant
    float Id_ref = 0;  // For PMSM, Id = 0 (maximum torque per amp)
    
    /* 6. PI control in dq frame */
    float Id_error = Id_ref - Id;
    float Iq_error = Iq_ref - Iq;
    
    static float Id_integral = 0, Iq_integral = 0;
    Id_integral += Id_error * dt;
    Iq_integral += Iq_error * dt;
    
    float Vd = Kp_d * Id_error + Ki_d * Id_integral;
    float Vq = Kp_q * Iq_error + Ki_q * Iq_integral;
    
    /* 7. Inverse Park transformation (dq → αβ) */
    float V_alpha = Vd * cos(theta) - Vq * sin(theta);
    float V_beta = Vd * sin(theta) + Vq * cos(theta);
    
    /* 8. Space Vector PWM generation */
    SpaceVectorPWM(V_alpha, V_beta, &duty_a, &duty_b, &duty_c);
    
    /* 9. Apply PWM to inverter */
    SetPWMDuty(PHASE_A, duty_a);
    SetPWMDuty(PHASE_B, duty_b);
    SetPWMDuty(PHASE_C, duty_c);
}
```

#### Rotor Position Sensing

- **Resolver**: Analog angular position sensor
- **Encoder**: Incremental or absolute encoder
- **Hall Sensors**: Low-resolution position (6-step commutation)
- **Sensorless Control**: Estimate position from back-EMF (advanced)

### 2. Inverter Control & PWM Strategies

The **inverter** converts DC (from battery) to three-phase AC (for motor) using power switches (IGBTs or MOSFETs).

#### Inverter Topology

- **Three-phase bridge**: 6 switches (2 per phase)
- **High-side** and **low-side** switches per phase
- Dead-time insertion (prevent shoot-through)

```
DC+ ──┬── SW1 ──┬── Phase A ──┐
      │         │             │
      │    SW4 ──┴── DC-      │
      │                       │  Motor
      ├── SW2 ──┬── Phase B ──┤
      │         │             │
      │    SW5 ──┴── DC-      │
      │                       │
      └── SW3 ──┬── Phase C ──┘
                │
           SW6 ──┴── DC-
```

#### PWM Strategies

**1. Sinusoidal PWM (SPWM)**
- Compare sinusoidal reference with triangular carrier
- Simple, but lower DC bus utilization (~86%)

**2. Space Vector PWM (SVPWM)**
- Directly synthesize voltage vector in αβ plane
- Higher DC bus utilization (~90%)
- Lower harmonic content
- **Standard in FOC implementations**

**3. Discontinuous PWM**
- Reduce switching losses by clamping one phase
- Used at high speeds

#### SVPWM Implementation
```c
void SpaceVectorPWM(float V_alpha, float V_beta, 
                    float* duty_a, float* duty_b, float* duty_c)
{
    float Vdc = ReadBatteryVoltage();
    float V_ref = sqrt(V_alpha * V_alpha + V_beta * V_beta);
    float angle = atan2(V_beta, V_alpha);  // Voltage vector angle
    
    /* Determine sector (1-6) */
    int sector = (int)(angle / (PI / 3)) + 1;
    
    /* Calculate switching times T1, T2, T0 */
    float T1, T2, T0;
    // ... sector-specific calculations ...
    
    /* Convert to duty cycles */
    *duty_a = calculate_duty_for_phase_A(T1, T2, T0, sector);
    *duty_b = calculate_duty_for_phase_B(T1, T2, T0, sector);
    *duty_c = calculate_duty_for_phase_C(T1, T2, T0, sector);
}
```

#### PWM Frequency Selection
- Typical: 10-20 kHz
- Higher frequency: Lower audible noise, higher switching losses
- Lower frequency: Higher efficiency, more noise/harmonics

### 3. Regenerative Braking Coordination

**Regenerative braking** converts kinetic energy back to electrical energy, improving efficiency and range.

#### Blended Braking Strategy

- **Regenerative braking**: Electric motor acts as generator
- **Friction braking**: Traditional hydraulic brakes
- **Coordination**: Seamlessly blend both for smooth deceleration

#### Regen Braking Control

```c
void RegenerativeBrakingControl(void)
{
    float brakePedalPosition = ReadBrakePedal();
    float vehicleSpeed = GetVehicleSpeed();
    float batterySOC = GetBatterySOC();
    float batteryTemp = GetBatteryTemp();
    
    /* Calculate total braking torque demand */
    float totalBrakeTorque = brakePedalPosition * MAX_BRAKE_TORQUE;
    
    /* Determine maximum regen torque available */
    float maxRegenTorque = CalculateMaxRegenTorque(vehicleSpeed, batterySOC, batteryTemp);
    
    /* Allocate regen vs friction braking */
    float regenTorque, frictionTorque;
    
    if (totalBrakeTorque <= maxRegenTorque)
    {
        /* Pure regen braking */
        regenTorque = totalBrakeTorque;
        frictionTorque = 0;
    }
    else
    {
        /* Regen + friction blending */
        regenTorque = maxRegenTorque;
        frictionTorque = totalBrakeTorque - maxRegenTorque;
    }
    
    /* Apply regen torque to motor */
    SetMotorTorque(-regenTorque);  // Negative = braking
    
    /* Apply friction braking via ABS/ESP module */
    RequestFrictionBraking(frictionTorque);
}

float CalculateMaxRegenTorque(float speed, float soc, float temp)
{
    float maxRegen = MAX_REGEN_TORQUE;
    
    /* Limit at low speed (avoid jerky stop) */
    if (speed < LOW_SPEED_THRESHOLD)
    {
        maxRegen *= (speed / LOW_SPEED_THRESHOLD);
    }
    
    /* Limit when battery is full */
    if (soc > HIGH_SOC_THRESHOLD)
    {
        maxRegen *= (1.0 - (soc - HIGH_SOC_THRESHOLD) / (100 - HIGH_SOC_THRESHOLD));
    }
    
    /* Limit when battery is cold */
    if (temp < COLD_TEMP_THRESHOLD)
    {
        maxRegen *= 0.5;  // 50% reduction
    }
    
    return maxRegen;
}
```

#### Regen Braking Strategies

**1. Pedal Lift Regen (One-Pedal Driving)**
- Aggressive regen when accelerator pedal released
- Can bring vehicle to complete stop
- Used in: Tesla, Nissan Leaf e-Pedal, Chevy Bolt

**2. Brake Pedal Blending**
- Regen activated by brake pedal
- Seamless transition to friction braking
- Driver feels consistent pedal feel

**3. Adjustable Regen Levels**
- Driver-selectable regen strength (e.g., paddles, modes)
- Low, Medium, High regen

#### Safety Considerations

- **Battery protection**: Reduce regen if battery full or cold
- **ABS integration**: Release regen during ABS event (wheel lock)
- **Torque blending**: Smooth transition between regen and friction
- **Fault handling**: Fallback to friction-only if motor/inverter fault

## 🔑 Key Concepts

- **FOC**: Field-Oriented Control - decoupled torque/flux control
- **Clarke/Park Transforms**: Coordinate transformations for FOC
- **dq frame**: Rotating reference frame (Id = flux, Iq = torque)
- **SVPWM**: Space Vector PWM - optimal PWM strategy
- **Regenerative Braking**: Energy recovery during deceleration

## 💡 Practical Examples

### Example 1: Torque Command to Current Reference
```c
/* Convert driver pedal input to motor torque command */
float acceleratorPedal = ReadAcceleratorPedal();  // 0-100%
float vehicleSpeed = GetVehicleSpeed();

/* Torque map (function of pedal and speed) */
float torqueCommand = TorqueLookupTable(acceleratorPedal, vehicleSpeed);

/* Limit torque based on battery power */
float batteryVoltage = GetBatteryVoltage();
float maxCurrent = GetBatteryMaxCurrent();
float maxPower = batteryVoltage * maxCurrent;
float motorSpeed = GetMotorSpeed();
float maxTorque = maxPower / motorSpeed;

if (torqueCommand > maxTorque)
    torqueCommand = maxTorque;

/* Convert torque to Iq current reference */
float Iq_ref = torqueCommand / MOTOR_TORQUE_CONSTANT;

SetIqReference(Iq_ref);
```

### Example 2: Field Weakening Control (High-Speed Operation)
```c
/* At high speeds, reduce Id (flux) to extend speed range */
void FieldWeakeningControl(void)
{
    float motorSpeed = GetMotorSpeed();
    float baseSpeed = MOTOR_BASE_SPEED;  // Rated speed
    
    if (motorSpeed > baseSpeed)
    {
        /* Field weakening region */
        float weakeningFactor = baseSpeed / motorSpeed;
        Id_ref = -RATED_FLUX_CURRENT * (1 - weakeningFactor);
    }
    else
    {
        /* Below base speed, maximum flux */
        Id_ref = 0;  // For surface-mounted PMSM
    }
    
    SetIdReference(Id_ref);
}
```

### Example 3: Creep Mode (Low-Speed Crawl)
```c
/* Implement ICE-like creep for driver convenience */
void CreepModeControl(void)
{
    if (GetVehicleSpeed() < 5 && GetBrakePedal() == 0 && GetGear() == DRIVE)
    {
        /* Apply small torque for creep */
        float creepTorque = CREEP_TORQUE_NM;  // e.g., 20 Nm
        SetMotorTorque(creepTorque);
    }
}
```

## 📚 References

- Bose, Bimal K. "Modern Power Electronics and AC Drives"
- Krishnan, R. "Electric Motor Drives: Modeling, Analysis, and Control"
- Texas Instruments: "Field Oriented Control of 3-Phase AC Motors"
- SAE J1772 (EV Charging)
- ISO 26262 (Functional safety for EV powertrain)

## 🎯 Study Goals

- [ ] Understand FOC principle and coordinate transformations
- [ ] Implement Clarke and Park transformations
- [ ] Design PI controllers for Id and Iq
- [ ] Generate SVPWM signals for inverter
- [ ] Coordinate regenerative and friction braking
- [ ] Handle battery constraints (SoC, temperature, power limits)
- [ ] Implement field weakening for high-speed operation
- [ ] Ensure functional safety (ISO 26262 ASIL-D)
