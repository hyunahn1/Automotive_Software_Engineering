# 3.1 Battery Management System (BMS)

The **Battery Management System (BMS)** is the critical system that monitors and manages lithium-ion battery packs in electric vehicles, ensuring safety, performance, and longevity.

## 📋 Contents

### 1. Cell Monitoring (Voltage, Temperature)

#### Voltage Monitoring

- **Cell Voltage Range**:
  - Typical Li-ion cell: 2.5V (discharged) to 4.2V (fully charged)
  - Operating range: 3.0V - 4.1V for longevity
  - **Overvoltage protection**: Disconnect at >4.3V
  - **Undervoltage protection**: Disconnect at <2.5V

- **Monitoring Architecture**:
  - **Cell Monitoring ICs** (e.g., LTC6811, TI BQ79xxx series)
  - Daisy-chain communication (isolated SPI, isoSPI)
  - Typical sampling rate: 1-10 Hz
  - Accuracy: ±2mV

- **Voltage Imbalance Detection**:
  - Compare all cell voltages
  - Alert if ΔV > threshold (e.g., 50mV)
  - Trigger balancing if needed

#### Temperature Monitoring

- **Thermistor Placement**:
  - NTC (Negative Temperature Coefficient) thermistors
  - Placement: Between cells, on module surface, coolant inlet/outlet
  - Typical: 10-20 sensors per battery pack

- **Temperature Limits**:
  - **Operating range**: 0°C to 50°C (typical)
  - **Optimal range**: 20°C to 30°C (for performance and longevity)
  - **Critical limits**:
    - > 60°C: Reduce power
    - > 70°C: Emergency shutdown
    - < -10°C: Limit charging current

- **Thermal Management Actions**:
  - Activate cooling (fans, liquid cooling)
  - Derate power (reduce current limit)
  - Warn driver / prevent operation

### 2. SoC (State of Charge) & SoH (State of Health) Algorithms

#### State of Charge (SoC)

**SoC** represents the remaining battery capacity, analogous to fuel gauge.

- **SoC Definition**:
  ```
  SoC = (Current Capacity / Maximum Capacity) × 100%
  ```

- **Estimation Methods**:

  **1. Coulomb Counting (Ampere-Hour Integration)**
  ```c
  SoC(t) = SoC(t0) + (1 / Capacity) × ∫ I(t) dt
  ```
  - Pros: Simple, real-time
  - Cons: Accumulates error over time, requires accurate initial SoC

  **2. Open Circuit Voltage (OCV) Method**
  - Use voltage-SoC lookup table when battery at rest
  - Pros: Accurate when relaxed
  - Cons: Requires rest period (15+ minutes)

  **3. Kalman Filter / Extended Kalman Filter (EKF)**
  - Combines coulomb counting and voltage measurement
  - Uses battery model (equivalent circuit model)
  - State estimation with noise filtering
  - Pros: Accurate and adaptive
  - Cons: Computationally intensive

  **4. Machine Learning Methods** (Advanced)
  - Neural networks trained on battery data
  - Adaptive to aging and temperature

- **Example EKF Implementation** (Simplified):
  ```c
  /* Battery equivalent circuit model */
  typedef struct {
      float R0;         // Internal resistance
      float R1, C1;     // RC pair
      float OCV;        // Open circuit voltage
  } BatteryModel_t;
  
  void EKF_SoC_Update(float voltage, float current, float dt)
  {
      /* Prediction step */
      SoC_predict = SoC_estimate - (current * dt) / (Capacity * 3600);
      
      /* Measurement update */
      float V_predict = OCV_from_SoC(SoC_predict) - current * R0;
      float innovation = voltage - V_predict;
      
      /* Kalman gain calculation */
      float K = P / (P + R_measurement);
      
      /* Update estimate */
      SoC_estimate = SoC_predict + K * innovation;
      P = (1 - K) * P + Q_process;
      
      /* Clamp SoC */
      if (SoC_estimate > 100) SoC_estimate = 100;
      if (SoC_estimate < 0) SoC_estimate = 0;
  }
  ```

#### State of Health (SoH)

**SoH** represents battery degradation and aging.

- **SoH Definition**:
  ```
  SoH = (Current Maximum Capacity / Initial Capacity) × 100%
  ```
  - New battery: SoH = 100%
  - End of life: SoH ≈ 70-80%

- **Degradation Mechanisms**:
  - **Capacity fade**: Loss of usable capacity
  - **Power fade**: Increase in internal resistance
  - Causes: Cycling, calendar aging, temperature, voltage stress

- **SoH Estimation Methods**:

  **1. Capacity Measurement**
  - Full charge-discharge cycle
  - Measure actual capacity via coulomb counting
  - Rarely performed (time-consuming)

  **2. Internal Resistance Measurement**
  ```
  R_internal = ΔV / ΔI
  ```
  - Pulse current and measure voltage drop
  - Resistance increases with aging

  **3. Incremental Capacity Analysis (ICA)**
  - Analyze dQ/dV curve during charging
  - Identify degradation signatures

  **4. Data-Driven Methods**
  - Machine learning on historical data
  - Cloud-based analysis with fleet data

### 3. Cell Balancing (Active/Passive)

**Cell balancing** equalizes the SoC of individual cells to maximize pack capacity and lifespan.

#### Why Balancing is Needed
- Manufacturing variations
- Temperature gradients
- Aging differences
- Results in cell imbalance → reduced pack capacity

#### Passive Balancing

- **Method**: Dissipate excess energy in resistors
- **Implementation**:
  - Bypass resistor across each cell
  - Discharge higher cells to match lowest cell
- **Control Logic**:
  ```c
  for (int cell = 0; cell < NUM_CELLS; cell++)
  {
      if (cellVoltage[cell] > (minCellVoltage + BALANCE_THRESHOLD))
      {
          EnableBalanceResistor(cell);
      }
      else
      {
          DisableBalanceResistor(cell);
      }
  }
  ```
- **Pros**: Simple, low cost
- **Cons**: Energy wasted as heat, slow

#### Active Balancing

- **Method**: Transfer energy from high cells to low cells (or to/from pack)
- **Topologies**:
  - Capacitor-based shuttling
  - Inductor-based (flyback, forward converter)
  - Transformer-based (isolated converters)
- **Pros**: Energy efficient, faster balancing
- **Cons**: Complex, expensive

- **Example Active Balancing**:
  ```
  Cell 1 (4.1V) ──→ [DC-DC Converter] ──→ Cell 3 (3.9V)
  
  Transfer energy from higher cell to lower cell
  ```

### 4. Thermal Management for Battery Packs

Proper thermal management is critical for safety, performance, and longevity.

#### Cooling Methods

**1. Air Cooling**
- Fans circulate air through pack
- Pros: Simple, low cost
- Cons: Less effective, temperature gradients
- Used in: Nissan Leaf (early models)

**2. Liquid Cooling**
- Coolant circulates through cold plates or channels
- Pros: Efficient, uniform temperature
- Cons: Complex, potential leakage
- Used in: Tesla, BMW, most modern EVs

**3. Refrigerant Cooling**
- Direct refrigerant cooling (like A/C system)
- Pros: Very efficient cooling
- Cons: Complex, expensive
- Used in: Jaguar I-PACE

**4. Phase Change Material (PCM)**
- Material absorbs heat during phase change
- Pros: Passive, no power consumption
- Cons: Limited capacity, regeneration needed

#### Heating Methods
- **Resistive Heating**: Heater elements in pack
- **Coolant Heating**: Heat coolant with PTC heater
- **Regenerative Heating**: Use motor heat or cabin heat

#### Thermal Management Control
```c
void BatteryThermalManagement(void)
{
    float maxCellTemp = GetMaxCellTemperature();
    float minCellTemp = GetMinCellTemperature();
    float avgCellTemp = GetAvgCellTemperature();
    
    /* Cooling control */
    if (maxCellTemp > COOLING_THRESHOLD_HIGH)
    {
        /* Aggressive cooling */
        SetCoolantPumpSpeed(100);
        SetFanSpeed(100);
        DeratePower(50);  // Reduce to 50% power
    }
    else if (maxCellTemp > COOLING_THRESHOLD_LOW)
    {
        /* Moderate cooling */
        SetCoolantPumpSpeed(50);
        SetFanSpeed(50);
    }
    else
    {
        /* No cooling needed */
        SetCoolantPumpSpeed(0);
        SetFanSpeed(0);
    }
    
    /* Heating control */
    if (minCellTemp < HEATING_THRESHOLD)
    {
        EnableBatteryHeater();
        LimitChargingCurrent(10);  // 10A max when cold
    }
    else
    {
        DisableBatteryHeater();
    }
    
    /* Temperature gradient check */
    if ((maxCellTemp - minCellTemp) > MAX_TEMP_GRADIENT)
    {
        /* Uneven temperature distribution */
        SetDTC(DTC_TEMP_GRADIENT_HIGH);
        DeratePower(25);
    }
}
```

## 🔑 Key Concepts

- **SoC**: State of Charge - remaining battery capacity (%)
- **SoH**: State of Health - battery degradation level (%)
- **OCV**: Open Circuit Voltage - voltage at rest
- **EKF**: Extended Kalman Filter - estimation algorithm
- **Cell Balancing**: Equalizing cell voltages for pack optimization
- **Thermal Management**: Maintaining optimal battery temperature

## 💡 Practical Examples

### Example 1: SoC Estimation with Coulomb Counting
```c
#define BATTERY_CAPACITY_AH  60.0
#define SAMPLING_PERIOD_S    1.0

float SoC = 100.0;  // Initial SoC

void BMS_SoC_Update(void)
{
    float current = ReadPackCurrent();  // Positive = discharge
    
    /* Coulomb counting */
    float capacity_used = (current * SAMPLING_PERIOD_S) / 3600.0;  // Ah
    SoC -= (capacity_used / BATTERY_CAPACITY_AH) * 100.0;
    
    /* Clamp SoC */
    if (SoC > 100.0) SoC = 100.0;
    if (SoC < 0.0) SoC = 0.0;
    
    /* Periodic calibration with OCV (when resting) */
    if (IsVehicleResting() && RestingTime() > 900)  // 15 min
    {
        float ocv = ReadPackVoltage();
        SoC = OCV_to_SoC_LookupTable(ocv);
    }
}
```

### Example 2: Cell Voltage Monitoring and Protection
```c
#define NUM_CELLS 96
#define OVERVOLTAGE_LIMIT   4.25
#define UNDERVOLTAGE_LIMIT  2.80
#define IMBALANCE_THRESHOLD 0.050  // 50mV

void BMS_CellMonitoring(void)
{
    float cellVoltages[NUM_CELLS];
    ReadAllCellVoltages(cellVoltages);
    
    float minVoltage = 5.0;
    float maxVoltage = 0.0;
    
    for (int i = 0; i < NUM_CELLS; i++)
    {
        /* Find min/max */
        if (cellVoltages[i] < minVoltage) minVoltage = cellVoltages[i];
        if (cellVoltages[i] > maxVoltage) maxVoltage = cellVoltages[i];
        
        /* Overvoltage protection */
        if (cellVoltages[i] > OVERVOLTAGE_LIMIT)
        {
            OpenMainContactor();
            SetDTC(DTC_CELL_OVERVOLTAGE);
            TriggerEmergencyShutdown();
        }
        
        /* Undervoltage protection */
        if (cellVoltages[i] < UNDERVOLTAGE_LIMIT)
        {
            OpenMainContactor();
            SetDTC(DTC_CELL_UNDERVOLTAGE);
            TriggerEmergencyShutdown();
        }
    }
    
    /* Check imbalance */
    float deltaV = maxVoltage - minVoltage;
    if (deltaV > IMBALANCE_THRESHOLD)
    {
        StartCellBalancing();
    }
}
```

### Example 3: SoH Estimation via Internal Resistance
```c
float BMS_EstimateSoH(void)
{
    static float R0_initial = 0.050;  // 50 mΩ (new battery)
    
    /* Apply pulse current and measure voltage drop */
    float V_before = ReadPackVoltage();
    ApplyLoadCurrent(100);  // 100A pulse
    Delay_ms(10);
    float V_after = ReadPackVoltage();
    DisableLoadCurrent();
    
    /* Calculate internal resistance */
    float deltaV = V_before - V_after;
    float R0_current = deltaV / 100.0;  // Ohm's law
    
    /* SoH based on resistance increase */
    /* Typically, R increases 50-100% at end of life */
    float SoH = 100.0 * (1.0 - ((R0_current - R0_initial) / R0_initial));
    
    if (SoH < 0) SoH = 0;
    if (SoH > 100) SoH = 100;
    
    return SoH;
}
```

## 📚 References

- IEC 62619 (Safety requirements for lithium-ion cells and batteries)
- ISO 12405 (Test procedures for lithium-ion traction batteries)
- UL 2580 (Safety standard for EV batteries)
- SAE J2929 (Safety standards for electric and hybrid vehicle propulsion battery systems)
- Andrea, Davide. "Battery Management Systems for Large Lithium-Ion Battery Packs"

## 🎯 Study Goals

- [ ] Understand cell voltage and temperature monitoring architecture
- [ ] Implement SoC estimation using coulomb counting and EKF
- [ ] Calculate SoH from capacity fade and resistance increase
- [ ] Design cell balancing algorithm (passive and active)
- [ ] Develop thermal management control strategy
- [ ] Implement battery protection (overvoltage, undervoltage, overtemperature)
- [ ] Integrate BMS with vehicle CAN network
