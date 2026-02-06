# 2.2 Chassis & Vehicle Dynamics

Chassis control systems ensure vehicle stability, safety, and optimal handling by managing braking, traction, and suspension systems.

## 📋 Contents

### 1. ABS (Anti-Lock Braking System) Logic

**ABS** prevents wheel lockup during braking, maintaining steering control and optimizing stopping distance.

#### System Components
- **Wheel Speed Sensors**: Monitor individual wheel speeds (4 sensors typically)
- **Hydraulic Modulator**: Control brake pressure (inlet/outlet valves per wheel)
- **ECU**: Calculate slip ratio and control valve actuation
- **Pump and Accumulator**: Restore brake pressure

#### Control Algorithm
- **Slip Ratio (λ)**:
  ```
  λ = (Vehicle speed - Wheel speed) / Vehicle speed
  ```
  - λ = 0: Free rolling (no braking)
  - λ = 1: Locked wheel
  - **Optimal slip**: λ = 0.1 - 0.2 (maximum friction)

- **Control Phases**:
  1. **Pressure Increase**: Normal braking
  2. **Pressure Hold**: Slip threshold exceeded, hold current pressure
  3. **Pressure Decrease**: Wheel deceleration too high, release pressure
  4. **Pressure Increase**: Wheel accelerating again, reapply pressure

- **Control Cycle**:
  ```
  Monitor wheel speeds → Calculate slip → Compare to threshold
       ↑                                          ↓
       └──────── Adjust brake pressure ───────────┘
  ```
  - Typical cycle frequency: 4-20 Hz

#### Implementation Logic
```c
if (slip_ratio > SLIP_THRESHOLD_HIGH)
{
    /* Wheel locking - reduce pressure */
    valve_state = PRESSURE_DECREASE;
}
else if (slip_ratio < SLIP_THRESHOLD_LOW)
{
    /* Safe to increase pressure */
    valve_state = PRESSURE_INCREASE;
}
else
{
    /* Hold current pressure */
    valve_state = PRESSURE_HOLD;
}
```

#### Road Surface Adaptation
- **High-μ surface** (dry asphalt): Higher slip threshold
- **Low-μ surface** (ice, snow): Lower slip threshold
- **μ-split condition**: Different friction on left/right wheels
  - Individual wheel control
  - Yaw moment compensation

### 2. ESP (Electronic Stability Program)

**ESP** (also ESC, Electronic Stability Control) prevents vehicle skidding and loss of control by applying brakes selectively and reducing engine torque.

#### System Components
- All ABS components plus:
- **Steering Angle Sensor**: Driver's intended direction
- **Yaw Rate Sensor**: Actual vehicle rotation rate
- **Lateral Acceleration Sensor**: Sideways G-forces
- **Engine Interface**: Torque reduction capability

#### Control Logic

- **Understeer Detection**:
  - Vehicle turns less than intended (front wheels lose grip)
  - **ESP Response**: Brake inside rear wheel → induce yaw rotation

- **Oversteer Detection**:
  - Vehicle turns more than intended (rear wheels lose grip)
  - **ESP Response**: Brake outside front wheel → counter yaw rotation

- **Control Decision**:
  ```
  Intended yaw rate (from steering) - Actual yaw rate = Yaw error
  
  If yaw error > threshold:
      Apply corrective braking + reduce engine torque
  ```

#### Intervention Strategy
```c
float steeringAngle = ReadSteeringAngleSensor();
float vehicleSpeed = GetVehicleSpeed();
float yawRateTarget = CalculateTargetYawRate(steeringAngle, vehicleSpeed);
float yawRateActual = ReadYawRateSensor();
float yawError = yawRateTarget - yawRateActual;

if (yawError > UNDERSTEER_THRESHOLD)
{
    /* Understeer: Brake inside rear wheel */
    ApplyBrake(INSIDE_REAR_WHEEL, brake_pressure);
}
else if (yawError < -OVERSTEER_THRESHOLD)
{
    /* Oversteer: Brake outside front wheel */
    ApplyBrake(OUTSIDE_FRONT_WHEEL, brake_pressure);
}

if (fabs(yawError) > TORQUE_REDUCTION_THRESHOLD)
{
    RequestEngineTorqueReduction(50);  // Reduce by 50%
}
```

### 3. Yaw Rate & Slip Ratio Control

#### Yaw Rate Control
- **Target Yaw Rate Calculation**:
  ```
  ωtarget = (v × δ) / (L × (1 + Kus × v²))
  ```
  Where:
  - ω = Yaw rate (rad/s)
  - v = Vehicle speed (m/s)
  - δ = Steering angle (rad)
  - L = Wheelbase (m)
  - Kus = Understeer gradient

- **Feedback Control**:
  - PID controller for yaw error
  - Output: Differential braking torque

#### Slip Angle Control
- **Front Slip Angle (αf)** and **Rear Slip Angle (αr)**
- **Neutral Steer**: αf ≈ αr (balanced handling)
- **Understeer**: αf > αr (front loses grip first)
- **Oversteer**: αr > αf (rear loses grip first)

### 4. Suspension Control (Damping)

Active and semi-active suspension systems improve ride comfort and handling.

#### Types

- **Passive Suspension**: Fixed damping (no control)
- **Semi-Active Suspension**: Variable damping (MagneRide, adaptive dampers)
- **Active Suspension**: Add/remove energy (hydraulic, pneumatic, electromagnetic)

#### Control Strategies

- **Sky-Hook Damping**:
  - Concept: Imagine damper connected to fixed point in sky
  - Minimize body motion relative to inertial frame
  - Algorithm:
    ```c
    if ((body_velocity * suspension_velocity) > 0)
    {
        /* Body and wheel moving same direction - increase damping */
        damping = MAX_DAMPING;
    }
    else
    {
        /* Moving opposite directions - decrease damping */
        damping = MIN_DAMPING;
    }
    ```

- **Road Preview**:
  - Use front sensors (camera, LIDAR) to preview road
  - Adjust suspension before reaching bump
  - Predictive control

- **Mode Selection**:
  - **Comfort Mode**: Soft damping (smooth ride)
  - **Sport Mode**: Stiff damping (better handling)
  - **Auto Mode**: Adaptive based on road and driving style

#### Sensors
- **Accelerometers**: Body and wheel acceleration
- **Height Sensors**: Suspension travel position
- **Pressure Sensors**: Pneumatic/hydraulic systems
- **Camera/LIDAR**: Road preview (advanced systems)

#### Example Control Logic
```c
/* Read sensors */
float bodyAccel = ReadBodyAccelerometer();
float wheelAccel = ReadWheelAccelerometer();
float suspensionTravel = ReadHeightSensor();

/* Determine road condition */
if (fabs(wheelAccel) > ROUGH_ROAD_THRESHOLD)
{
    /* Rough road - increase comfort */
    dampingLevel = SOFT;
}
else if (lateralAccel > HIGH_CORNERING_THRESHOLD)
{
    /* High cornering - increase support */
    dampingLevel = STIFF;
}
else
{
    /* Normal driving */
    dampingLevel = MEDIUM;
}

SetDamperCurrent(dampingLevel);
```

## 🔑 Key Concepts

- **Slip Ratio (λ)**: Measure of wheel slip during braking
- **Yaw Rate (ω)**: Vehicle rotation rate around vertical axis
- **Understeer**: Front wheels lose grip (vehicle turns less)
- **Oversteer**: Rear wheels lose grip (vehicle turns more)
- **μ-split**: Different friction coefficients on left/right wheels
- **Sky-Hook Damping**: Damping control relative to inertial reference

## 💡 Practical Examples

### Example 1: ABS Control Cycle
```c
#define SLIP_THRESHOLD_LOW  0.08   // 8% slip
#define SLIP_THRESHOLD_HIGH 0.20   // 20% slip

void ABS_ControlTask(void)
{
    for (int wheel = 0; wheel < 4; wheel++)
    {
        float wheelSpeed = ReadWheelSpeed(wheel);
        float vehicleSpeed = EstimateVehicleSpeed();
        float slipRatio = (vehicleSpeed - wheelSpeed) / vehicleSpeed;
        
        switch (abs_state[wheel])
        {
            case PRESSURE_INCREASE:
                if (slipRatio > SLIP_THRESHOLD_HIGH)
                {
                    abs_state[wheel] = PRESSURE_HOLD;
                    SetValve(wheel, VALVE_CLOSE_INLET);
                }
                break;
                
            case PRESSURE_HOLD:
                if (slipRatio > SLIP_THRESHOLD_HIGH + 0.05)
                {
                    abs_state[wheel] = PRESSURE_DECREASE;
                    SetValve(wheel, VALVE_OPEN_OUTLET);
                }
                else if (slipRatio < SLIP_THRESHOLD_LOW)
                {
                    abs_state[wheel] = PRESSURE_INCREASE;
                    SetValve(wheel, VALVE_OPEN_INLET);
                }
                break;
                
            case PRESSURE_DECREASE:
                if (slipRatio < SLIP_THRESHOLD_LOW)
                {
                    abs_state[wheel] = PRESSURE_INCREASE;
                    SetValve(wheel, VALVE_OPEN_INLET);
                }
                break;
        }
    }
}
```

### Example 2: ESP Yaw Control
```c
/* Calculate target yaw rate based on driver input */
float CalculateTargetYawRate(float steeringAngle, float velocity)
{
    const float WHEELBASE = 2.7;  // meters
    const float UNDERSTEER_GRADIENT = 0.001;
    
    float targetYaw = (velocity * steeringAngle) / 
                      (WHEELBASE * (1 + UNDERSTEER_GRADIENT * velocity * velocity));
    
    return targetYaw;
}

/* ESP intervention logic */
void ESP_ControlTask(void)
{
    float steeringAngle = ReadSteeringAngle() * DEG_TO_RAD;
    float velocity = GetVehicleSpeed();
    float yawTarget = CalculateTargetYawRate(steeringAngle, velocity);
    float yawActual = ReadYawRate();
    float yawError = yawTarget - yawActual;
    
    if (yawError > UNDERSTEER_THRESHOLD)
    {
        /* Understeer - brake inside rear */
        float brakePressure = Kp_yaw * yawError;
        ApplyIndividualBrake(REAR_LEFT, brakePressure);
        RequestTorqueReduction(30);  // 30% reduction
    }
    else if (yawError < -OVERSTEER_THRESHOLD)
    {
        /* Oversteer - brake outside front */
        float brakePressure = Kp_yaw * fabs(yawError);
        ApplyIndividualBrake(FRONT_RIGHT, brakePressure);
        RequestTorqueReduction(50);  // 50% reduction
    }
}
```

### Example 3: Semi-Active Suspension Control
```c
/* Sky-hook damping control */
void SuspensionControlTask(void)
{
    for (int corner = 0; corner < 4; corner++)
    {
        float bodyVelocity = GetBodyVelocity(corner);
        float wheelVelocity = GetWheelVelocity(corner);
        float suspensionVelocity = bodyVelocity - wheelVelocity;
        
        /* Sky-hook algorithm */
        if ((bodyVelocity * suspensionVelocity) > 0)
        {
            /* Increase damping */
            dampingCoeff[corner] = MAX_DAMPING;
        }
        else
        {
            /* Decrease damping */
            dampingCoeff[corner] = MIN_DAMPING;
        }
        
        /* Apply driver mode preference */
        if (driverMode == SPORT_MODE)
            dampingCoeff[corner] *= 1.5;
        
        SetDamperCurrent(corner, dampingCoeff[corner]);
    }
}
```

## 📚 References

- ISO 26262 (Safety requirements for ABS/ESP)
- Bosch Automotive Handbook (Chassis Systems)
- SAE J2564 (ESC Performance Requirements)
- Rajamani, Rajesh. "Vehicle Dynamics and Control"
- Milliken & Milliken. "Race Car Vehicle Dynamics"

## 🎯 Study Goals

- [ ] Understand ABS slip ratio control algorithm
- [ ] Explain ESP understeer/oversteer detection and correction
- [ ] Calculate target yaw rate from steering input
- [ ] Design ABS control state machine
- [ ] Implement sky-hook damping control
- [ ] Analyze μ-split braking scenarios
- [ ] Integrate chassis systems with vehicle safety architecture
