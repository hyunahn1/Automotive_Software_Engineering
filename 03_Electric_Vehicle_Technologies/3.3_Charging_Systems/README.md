# 3.3 Charging Systems

Electric vehicle charging systems enable energy transfer from the grid to the vehicle battery. Understanding charging standards, communication protocols, and control strategies is essential.

## 📋 Contents

### 1. Charging Standards (CCS, CHAdeMO, GB/T)

#### Charging Types

**Level 1: AC Charging (Slow)**
- Standard household outlet
- 120V AC (US) or 230V AC (EU)
- Power: 1.4-1.9 kW
- Charging time: 8-20 hours

**Level 2: AC Charging (Normal)**
- Dedicated EVSE (Electric Vehicle Supply Equipment)
- 240V AC (US) or 400V AC (EU)
- Power: 3.7-22 kW
- Charging time: 3-8 hours
- Most common for home/workplace charging

**Level 3: DC Fast Charging (Rapid)**
- Direct DC to battery (bypasses on-board charger)
- 50-350 kW
- Charging time: 15-45 minutes (to 80%)
- Used at public charging stations

#### Charging Connectors

**1. Type 1 (SAE J1772)**
- Single-phase AC charging
- 120/240V, up to 7.4 kW
- Common in: North America, Japan
- 5 pins: L1, L2, Ground, Pilot, Proximity

**2. Type 2 (Mennekes / IEC 62196-2)**
- Three-phase AC charging
- 230/400V, up to 43 kW (22 kW typical)
- Common in: Europe
- 7 pins: L1, L2, L3, Neutral, Ground, CP, PP

**3. CCS (Combined Charging System)**
- **CCS1** (Type 1 + DC): North America
- **CCS2** (Type 2 + DC): Europe
- AC + DC charging in one connector
- DC fast charging up to 350 kW
- Standardized by ISO 15118

**4. CHAdeMO**
- DC fast charging standard
- Developed in Japan (Nissan, Mitsubishi)
- Up to 62.5 kW (CHAdeMO 1.0)
- Up to 400 kW (CHAdeMO 3.0, under development)
- Bidirectional charging support (V2G, V2H)

**5. GB/T**
- Chinese charging standard (GB/T 20234)
- AC and DC versions
- DC fast charging up to 237.5 kW
- Mandatory in China

**6. Tesla Supercharger (Proprietary)**
- Tesla-specific connector (North America, older)
- Up to 250 kW (V3 Supercharger)
- **NACS** (North American Charging Standard): Tesla opened in 2023
- Becoming industry standard in North America

### 2. EVSE Communication (PLC, PWM)

#### AC Charging Communication (Type 1/2)

**Control Pilot (CP) Signal - PWM**
- ±12V square wave, 1 kHz
- **Duty cycle** encodes maximum current available
  ```
  Imax (A) = Duty Cycle (%) × 0.6    (for duty 10-85%)
  Imax (A) = (Duty Cycle - 64) × 2.5  (for duty 85-96%)
  ```
- **Voltage levels** indicate states:
  - +12V: EVSE present, no vehicle
  - +9V: Vehicle connected
  - +6V: Vehicle ready to charge
  - +3V: Charging with ventilation required
  - -12V: Fault

**Proximity Pilot (PP)**
- Resistor coding in cable
- Indicates cable current rating
- Prevents vehicle from driving away while plugged in

**Example Control Pilot Decoding:**
```c
void DecodeCPSignal(void)
{
    float dutyCycle = ReadCPDutyCycle();
    float voltage = ReadCPVoltage();
    
    /* Decode maximum current */
    float maxCurrent;
    if (dutyCycle >= 10 && dutyCycle <= 85)
    {
        maxCurrent = dutyCycle * 0.6;
    }
    else if (dutyCycle >= 85 && dutyCycle <= 96)
    {
        maxCurrent = (dutyCycle - 64) * 2.5;
    }
    
    /* Decode charging state */
    if (voltage > 11.0 && voltage < 13.0)
        state = EVSE_PRESENT;
    else if (voltage > 8.0 && voltage < 10.0)
        state = VEHICLE_CONNECTED;
    else if (voltage > 5.0 && voltage < 7.0)
        state = READY_TO_CHARGE;
    else if (voltage > 2.0 && voltage < 4.0)
        state = CHARGING_WITH_VENTILATION;
    else if (voltage < -11.0)
        state = FAULT;
}
```

#### DC Fast Charging Communication

**CAN Bus Communication**
- Used in CHAdeMO
- 500 kbps CAN
- Messages exchange:
  - Vehicle: Battery specs, SoC, voltage/current limits
  - Charger: Available power, status
  - Handshake and control

**PLC (Power Line Communication)**
- Used in CCS (ISO 15118)
- Communication over charging cable itself
- **HomePlug Green PHY** standard
- Higher-level protocols:
  - **ISO 15118**: Plug & Charge, V2G communication
  - Authentication, billing, smart charging

### 3. OBC (On-Board Charger) Control

The **On-Board Charger (OBC)** converts AC from EVSE to DC for battery charging.

#### OBC Architecture

```
AC Input (EVSE) → EMI Filter → PFC Stage → DC-DC Converter → Battery
                                  ↑                ↑
                           Power Factor       Voltage/Current
                           Correction         Regulation
```

**Components:**
- **EMI Filter**: Reduce electromagnetic interference
- **PFC (Power Factor Correction)**: Improve power factor (target: >0.95)
- **DC-DC Converter**: Regulate voltage/current to battery requirements
- **Control MCU**: Manage charging process

#### PFC Stage

- **Purpose**: Draw sinusoidal current from grid (reduce harmonics)
- **Topology**: Boost converter (most common)
- **Control**: Average current mode control
- **Output**: ~400V DC bus

```c
void PFC_Control(void)
{
    float v_grid = ReadGridVoltage();      // AC grid voltage
    float i_grid = ReadGridCurrent();      // AC grid current
    float v_dc_bus = ReadDCBusVoltage();   // DC bus voltage
    
    /* Target DC bus voltage */
    float v_dc_target = 400.0;
    
    /* Voltage loop (outer loop) */
    float v_error = v_dc_target - v_dc_bus;
    float i_ref_amplitude = PI_Control(v_error, Kp_v, Ki_v);
    
    /* Current reference (sinusoidal, in-phase with voltage) */
    float i_ref = i_ref_amplitude * sin(grid_phase);
    
    /* Current loop (inner loop) */
    float i_error = i_ref - i_grid;
    float duty = PI_Control(i_error, Kp_i, Ki_i);
    
    SetPWMDuty(duty);
}
```

#### DC-DC Converter Stage

- **Purpose**: Regulate voltage and current to battery
- **Topology**: LLC resonant, phase-shifted full-bridge, etc.
- **Control modes**:
  - **CC (Constant Current)**: Initial charging phase
  - **CV (Constant Voltage)**: Final charging phase (taper)
  - **CP (Constant Power)**: Optional (maximize charging speed)

```c
void BatteryChargingControl(void)
{
    float v_battery = ReadBatteryVoltage();
    float i_battery = ReadBatteryCurrent();
    float soc = GetBatterySOC();
    float temp = GetBatteryTemp();
    
    /* Get charging profile from BMS */
    float i_max = BMS_GetMaxChargeCurrent(soc, temp);
    float v_max = BMS_GetMaxChargeVoltage(soc);
    
    /* Determine charging mode */
    if (v_battery < v_max - 5.0)
    {
        /* Constant Current mode */
        float i_target = i_max;
        float i_error = i_target - i_battery;
        float duty = PI_Control(i_error, Kp_cc, Ki_cc);
        SetConverterPWM(duty);
    }
    else
    {
        /* Constant Voltage mode */
        float v_target = v_max;
        float v_error = v_target - v_battery;
        float duty = PI_Control(v_error, Kp_cv, Ki_cv);
        SetConverterPWM(duty);
        
        /* Terminate when current tapers to low value */
        if (i_battery < TERMINATION_CURRENT)
        {
            StopCharging();
        }
    }
}
```

#### Charging Sequence

1. **Plug-in Detection**: Detect EVSE via CP signal
2. **Handshake**: Exchange capabilities (current limit, protocols)
3. **Authentication**: ISO 15118 Plug & Charge or RFID
4. **Pre-charge**: Check contactors, pre-charge DC bus
5. **Main Charging**: CC-CV charging controlled by BMS
6. **Termination**: Charge complete or user stop
7. **Disconnect**: Open contactors, signal OK to unplug

```c
void ChargingStateMachine(void)
{
    static ChargingState_t state = IDLE;
    
    switch (state)
    {
        case IDLE:
            if (PlugDetected())
                state = HANDSHAKE;
            break;
            
        case HANDSHAKE:
            if (CommunicationEstablished())
            {
                maxCurrent = GetEVSEMaxCurrent();
                state = AUTHENTICATION;
            }
            break;
            
        case AUTHENTICATION:
            if (AuthenticationSuccess())
                state = PRECHARGE;
            else
                state = FAULT;
            break;
            
        case PRECHARGE:
            PrechargeContactors();
            if (PrechargeComplete())
            {
                CloseMainContactors();
                state = CHARGING;
            }
            break;
            
        case CHARGING:
            BatteryChargingControl();
            if (ChargingComplete() || UserStopRequested())
                state = TERMINATION;
            break;
            
        case TERMINATION:
            StopCharging();
            OpenContactors();
            state = COMPLETE;
            break;
            
        case COMPLETE:
            SignalOKToUnplug();
            if (PlugRemoved())
                state = IDLE;
            break;
            
        case FAULT:
            HandleChargingFault();
            break;
    }
}
```

#### Bidirectional Charging (V2G, V2H)

- **V2G** (Vehicle-to-Grid): EV supplies power back to grid
- **V2H** (Vehicle-to-Home): EV supplies power to home
- **V2L** (Vehicle-to-Load): EV as portable power source
- Requires bidirectional OBC or DC charger
- Use cases:
  - Grid stabilization (frequency regulation)
  - Peak shaving
  - Backup power during outages

## 🔑 Key Concepts

- **EVSE**: Electric Vehicle Supply Equipment (charging station)
- **OBC**: On-Board Charger (AC to DC converter in vehicle)
- **PFC**: Power Factor Correction (improve grid power quality)
- **CC-CV**: Constant Current - Constant Voltage (charging profile)
- **ISO 15118**: High-level communication for Plug & Charge
- **V2G**: Vehicle-to-Grid (bidirectional power flow)

## 💡 Practical Examples

### Example 1: J1772 Control Pilot State Machine
```c
void J1772_StateMachine(void)
{
    float cp_voltage = ReadCPVoltage();
    
    if (cp_voltage > 11.0)
    {
        /* State A: EVSE present, no vehicle */
        DisableCharging();
    }
    else if (cp_voltage > 8.0 && cp_voltage < 10.0)
    {
        /* State B: Vehicle connected */
        PrepareForCharging();
        PullCPToLowerVoltage();  // Vehicle indicates ready
    }
    else if (cp_voltage > 5.0 && cp_voltage < 7.0)
    {
        /* State C: Ready to charge */
        CloseContactors();
        StartCharging();
    }
    else if (cp_voltage < -11.0)
    {
        /* State F: Fault */
        EmergencyStop();
    }
}
```

### Example 2: CC-CV Charging Curve
```c
/* Typical Li-ion charging profile */
void ChargingProfile(void)
{
    float voltage = GetBatteryVoltage();
    float current = GetBatteryCurrent();
    
    /* Phase 1: Constant Current (bulk charging) */
    if (voltage < MAX_VOLTAGE - 0.1)
    {
        SetChargingMode(CONSTANT_CURRENT);
        SetChargeCurrent(MAX_CURRENT);  // e.g., 0.5C or 1C
    }
    /* Phase 2: Constant Voltage (absorption) */
    else
    {
        SetChargingMode(CONSTANT_VOLTAGE);
        SetChargeVoltage(MAX_VOLTAGE);  // e.g., 4.2V per cell
        
        /* Terminate when current drops below threshold */
        if (current < 0.05 * MAX_CURRENT)  // 5% of max
        {
            StopCharging();
        }
    }
}
```

### Example 3: ISO 15118 Plug & Charge
```c
void ISO15118_PlugAndCharge(void)
{
    /* High-level communication over PLC */
    
    /* 1. SLAC (Signal Level Attenuation Characterization) */
    PerformSLAC();  // Establish PLC link
    
    /* 2. Session Setup */
    SendSessionSetupRequest();
    ReceiveSessionSetupResponse();
    
    /* 3. Service Discovery */
    SendServiceDiscoveryRequest();
    ReceiveServiceList();  // Available services (charging, payment, etc.)
    
    /* 4. Authentication */
    SendCertificate();  // Vehicle certificate
    if (AuthenticationOK())
    {
        /* 5. Charging Parameter Exchange */
        SendChargingParameters(MAX_VOLTAGE, MAX_CURRENT, TARGET_SOC);
        ReceiveChargingSchedule();
        
        /* 6. Start Charging */
        SendChargeLoopRequest();
        StartChargingLoop();
    }
}
```

## 📚 References

- SAE J1772 (AC Level 1 and Level 2 Charging)
- ISO 15118 (Vehicle to Grid Communication Interface)
- IEC 61851 (Electric Vehicle Conductive Charging System)
- CHAdeMO Protocol Specification
- CCS (Combined Charging System) DIN 70121
- GB/T 20234 (Chinese EV Charging Standard)

## 🎯 Study Goals

- [ ] Understand different charging levels and connectors
- [ ] Decode J1772 Control Pilot signal
- [ ] Implement PFC control for OBC
- [ ] Design CC-CV charging algorithm
- [ ] Integrate OBC with BMS for safe charging
- [ ] Understand ISO 15118 Plug & Charge flow
- [ ] Compare CCS, CHAdeMO, and GB/T standards
- [ ] Explore V2G bidirectional charging
