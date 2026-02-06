# 2.3 Body and Comfort

Body control systems manage comfort, convenience, and safety features that enhance the user experience in modern vehicles.

## 📋 Contents

### 1. Door/Window/Seat Control Logic

#### Door Control

- **Components**:
  - Door lock actuators (solenoid or motor)
  - Door handle sensors (hall effect, capacitive)
  - Door position switches
  - Central locking system

- **Features**:
  - **Central Locking**: All doors lock/unlock together
  - **Selective Unlocking**: Driver door only, then all doors
  - **Auto-lock**: Lock when vehicle exceeds threshold speed
  - **Crash Unlock**: Unlock all doors after airbag deployment
  - **Keyless Entry**: Proximity detection and authorization

- **Safety Functions**:
  - Child safety lock (rear doors)
  - Anti-pinch protection for power doors
  - Emergency unlock (inside handle always functional)

- **Example Control Logic**:
  ```c
  void DoorControlTask(void)
  {
      if (KeyFobUnlockPressed())
      {
          if (unlock_count == 0)
          {
              /* First press - driver door only */
              UnlockDoor(DRIVER_DOOR);
              unlock_count = 1;
              StartTimer(SELECTIVE_UNLOCK_TIMER, 3000);  // 3 sec window
          }
          else
          {
              /* Second press or timer expired - all doors */
              UnlockAllDoors();
              unlock_count = 0;
          }
      }
      
      if (VehicleSpeed() > AUTO_LOCK_THRESHOLD)
      {
          LockAllDoors();
      }
      
      if (CrashDetected())
      {
          UnlockAllDoors();
          EnableInteriorLights();
      }
  }
  ```

#### Window Control

- **Components**:
  - Window lift motors (DC motors)
  - Position sensors (hall effect)
  - Control switches (with auto up/down)
  - Current sensors (for anti-pinch)

- **Features**:
  - **One-Touch Up/Down**: Full open/close with single press
  - **Anti-Pinch Protection**: Reverse direction if obstruction detected
  - **Rain Sensing**: Auto-close windows when rain detected
  - **Speed-Based Auto-Close**: Close sunroof at high speed
  - **Ventilation Mode**: Slightly open windows when parked

- **Anti-Pinch Detection**:
  - **Current monitoring**: Sudden increase in motor current
  - **Position monitoring**: Unexpected stop or slow-down
  - **Force threshold**: Typically 100N max pinch force
  - **Response**: Immediate reversal and stop

- **Example Anti-Pinch Logic**:
  ```c
  void WindowControlTask(void)
  {
      float motorCurrent = ReadMotorCurrent(DRIVER_WINDOW);
      float windowPosition = ReadWindowPosition(DRIVER_WINDOW);
      
      if (window_state == CLOSING)
      {
          if (motorCurrent > PINCH_CURRENT_THRESHOLD)
          {
              /* Obstruction detected */
              StopMotor(DRIVER_WINDOW);
              ReverseMotor(DRIVER_WINDOW, 50);  // Reverse 50mm
              SetDTC(DTC_WINDOW_OBSTRUCTION);
          }
          
          if (windowPosition <= 0)
          {
              /* Fully closed */
              StopMotor(DRIVER_WINDOW);
              window_state = IDLE;
          }
      }
  }
  ```

#### Seat Control

- **Components**:
  - Multiple motors (recline, height, fore-aft, lumbar)
  - Position sensors (potentiometers, hall sensors)
  - Memory module (stores preferred positions)
  - Heating/cooling/massage elements

- **Features**:
  - **Memory Seats**: Store 2-3 driver profiles
  - **Easy Entry/Exit**: Automatic seat movement
  - **Welcome Function**: Seat moves back when door opens
  - **Massage Function**: Pneumatic bladders or motors
  - **Ventilation**: Fans in seat cushion and backrest

- **Safety Considerations**:
  - Anti-trap protection (similar to window anti-pinch)
  - Disable movement when vehicle in motion
  - Priority to manual control over automatic functions

- **Example Memory Seat**:
  ```c
  typedef struct {
      uint16 recline_position;
      uint16 height_position;
      uint16 foreaft_position;
      uint16 lumbar_position;
  } SeatProfile_t;
  
  SeatProfile_t seat_memory[3];  // 3 memory positions
  
  void RecallSeatMemory(uint8 profile)
  {
      if (profile < 3)
      {
          MoveSeatTo(RECLINE, seat_memory[profile].recline_position);
          MoveSeatTo(HEIGHT, seat_memory[profile].height_position);
          MoveSeatTo(FOREAFT, seat_memory[profile].foreaft_position);
          MoveSeatTo(LUMBAR, seat_memory[profile].lumbar_position);
      }
  }
  
  void StoreSeatMemory(uint8 profile)
  {
      seat_memory[profile].recline_position = GetCurrentPosition(RECLINE);
      seat_memory[profile].height_position = GetCurrentPosition(HEIGHT);
      seat_memory[profile].foreaft_position = GetCurrentPosition(FOREAFT);
      seat_memory[profile].lumbar_position = GetCurrentPosition(LUMBAR);
      
      SaveToEEPROM(&seat_memory[profile], sizeof(SeatProfile_t));
  }
  ```

### 2. Lighting Systems (Matrix LED)

#### Traditional Lighting
- Low beam / High beam
- Daytime running lights (DRL)
- Turn signals / Hazard lights
- Brake lights / Reverse lights
- License plate lights
- Interior ambient lighting

#### Adaptive Front Lighting System (AFS)
- **Static Cornering**: Fixed side illumination when turning
- **Dynamic Cornering**: Headlights swivel with steering angle
- **Highway Mode**: Extended range at high speed
- **City Mode**: Wider beam at low speed
- **Bad Weather Mode**: Reduced glare in rain/snow

#### Matrix LED / Adaptive Driving Beam (ADB)

- **Technology**:
  - Array of individually controlled LED segments (10-100+ LEDs)
  - Camera detects oncoming and preceding vehicles
  - Selective masking of light to avoid glare

- **Operation**:
  ```
  Camera detects vehicle → Calculate position → Mask LED segments
                                                        ↓
  Full high-beam illumination except masked areas (no glare)
  ```

- **Benefits**:
  - Maximum visibility without blinding other drivers
  - No need to manually switch high/low beam
  - Improved safety on dark roads

- **Control Algorithm**:
  ```c
  void MatrixLEDControlTask(void)
  {
      VehicleList_t detectedVehicles = GetCameraDetectedVehicles();
      
      /* Start with full high beam */
      uint32 ledMask = 0xFFFFFFFF;  // All LEDs on
      
      for (int i = 0; i < detectedVehicles.count; i++)
      {
          float azimuth = detectedVehicles[i].azimuth;  // Horizontal angle
          float distance = detectedVehicles[i].distance;
          
          /* Calculate which LED segments to turn off */
          uint8 startSegment = AngleToSegment(azimuth - 2.0);
          uint8 endSegment = AngleToSegment(azimuth + 2.0);
          
          /* Mask these segments */
          for (uint8 seg = startSegment; seg <= endSegment; seg++)
          {
              ledMask &= ~(1 << seg);
          }
      }
      
      /* Apply mask to LED array */
      SetLEDMask(ledMask);
  }
  ```

#### Interior Lighting
- **Ambient Lighting**: Customizable color and intensity
- **Welcome/Goodbye Animation**: Lighting sequence on entry/exit
- **Driver Alert**: Pulsing lights for warnings
- **Zones**: Footwell, door panels, dashboard, overhead

### 3. HVAC Control

**HVAC** (Heating, Ventilation, Air Conditioning) systems maintain cabin comfort.

#### Components

- **Sensors**:
  - Cabin temperature sensor
  - Outside temperature sensor
  - Sunlight sensor (solar load)
  - Humidity sensor
  - Air quality sensor (PM2.5, CO, NOx)

- **Actuators**:
  - Blower motor (variable speed)
  - Blend door actuators (hot/cold air mix)
  - Mode door actuators (vent, floor, defrost)
  - Recirculation door actuator
  - Compressor clutch (A/C on/off)

#### Control Strategies

- **Target Temperature Control**:
  - Driver sets desired temperature (e.g., 22°C)
  - System adjusts blend doors and fan speed
  - PID control for smooth regulation

- **Zone Control**:
  - Separate control for driver and passenger
  - Rear passenger zones (luxury vehicles)
  - Independent temperature, fan speed, air distribution

- **Auto Mode**:
  - Fully automatic control based on sensor inputs
  - Considers:
    - Cabin temperature
    - Outside temperature
    - Solar load (sun position and intensity)
    - Humidity (fog prevention)

- **Control Algorithm**:
  ```c
  void HVAC_ControlTask(void)
  {
      float cabinTemp = ReadCabinTemperature();
      float targetTemp = GetUserSetpoint();
      float outsideTemp = ReadOutsideTemperature();
      float solarLoad = ReadSolarSensor();
      
      /* Calculate temperature error */
      float tempError = targetTemp - cabinTemp;
      
      /* PID control for blend door position */
      static float integral = 0, prev_error = 0;
      integral += tempError * dt;
      float derivative = (tempError - prev_error) / dt;
      float blendPosition = Kp * tempError + Ki * integral + Kd * derivative;
      prev_error = tempError;
      
      /* Clamp blend door position */
      if (blendPosition > 100) blendPosition = 100;
      if (blendPosition < 0) blendPosition = 0;
      
      SetBlendDoorPosition(blendPosition);
      
      /* Fan speed based on temperature error magnitude */
      uint8 fanSpeed = (uint8)(fabs(tempError) * 10);
      if (fanSpeed > 100) fanSpeed = 100;
      SetFanSpeed(fanSpeed);
      
      /* A/C compressor control */
      if (cabinTemp > targetTemp + 2.0 && outsideTemp > 10.0)
      {
          EnableACCompressor();
      }
      else if (cabinTemp < targetTemp - 1.0)
      {
          DisableACCompressor();
      }
      
      /* Solar load compensation */
      if (solarLoad > HIGH_SOLAR_THRESHOLD)
      {
          /* Increase cooling effort */
          fanSpeed += 20;
          EnableACCompressor();
      }
  }
  ```

#### Air Quality Management
- **Recirculation Mode**: Use cabin air (better cooling, less pollution)
- **Fresh Air Mode**: Outside air (prevent CO2 buildup)
- **Auto Air Quality**: Switch based on air quality sensor
- **Cabin Filter**: HEPA filter for particulates

#### Defrost/Demist
- **Windshield Defrost**: Max heat + high fan + A/C (dehumidify)
- **Rear Window Defrost**: Resistive heating elements
- **Side Mirror Defrost**: Integrated heating elements

## 🔑 Key Concepts

- **Central Locking**: Simultaneous control of all door locks
- **Anti-Pinch**: Safety mechanism to prevent injury from power windows/doors
- **Matrix LED**: Adaptive high beam with selective masking
- **Zone Control**: Independent climate control for different cabin areas
- **PID Control**: Proportional-Integral-Derivative control for smooth HVAC regulation

## 💡 Practical Examples

### Example 1: Keyless Entry
```c
void KeylessEntryTask(void)
{
    uint8 keyfobDetected = DetectKeyfobProximity();
    bool doorHandleTouched = ReadDoorHandleSensor(DRIVER_DOOR);
    
    if (keyfobDetected && doorHandleTouched)
    {
        /* Authenticate keyfob */
        if (AuthenticateKeyfob())
        {
            UnlockDoor(DRIVER_DOOR);
            EnableWelcomeLighting();
            AdjustSeatToMemory(GetKeyfobProfile());
        }
        else
        {
            /* Authentication failed */
            FlashHazardLights(3);
        }
    }
}
```

### Example 2: Rain-Sensing Window Control
```c
void RainSensingTask(void)
{
    static bool rainDetectedPreviously = false;
    bool rainDetected = ReadRainSensor();
    
    if (rainDetected && !rainDetectedPreviously)
    {
        /* Rain just started */
        if (WindowIsOpen(DRIVER_WINDOW) || WindowIsOpen(SUNROOF))
        {
            CloseWindow(DRIVER_WINDOW);
            CloseWindow(PASSENGER_WINDOW);
            CloseSunroof();
        }
        
        rainDetectedPreviously = true;
    }
    else if (!rainDetected)
    {
        rainDetectedPreviously = false;
    }
}
```

### Example 3: Dual-Zone Climate Control
```c
void DualZoneClimateControl(void)
{
    /* Driver zone */
    float driverTemp = ReadTemperature(DRIVER_ZONE);
    float driverSetpoint = GetSetpoint(DRIVER_ZONE);
    float driverError = driverSetpoint - driverTemp;
    uint8 driverBlend = PID_Control(driverError, DRIVER_ZONE);
    SetBlendDoor(DRIVER_ZONE, driverBlend);
    
    /* Passenger zone */
    float passengerTemp = ReadTemperature(PASSENGER_ZONE);
    float passengerSetpoint = GetSetpoint(PASSENGER_ZONE);
    float passengerError = passengerSetpoint - passengerTemp;
    uint8 passengerBlend = PID_Control(passengerError, PASSENGER_ZONE);
    SetBlendDoor(PASSENGER_ZONE, passengerBlend);
    
    /* Common blower (average demand) */
    uint8 fanSpeed = (abs(driverError) + abs(passengerError)) * 5;
    SetFanSpeed(fanSpeed);
}
```

## 📚 References

- SAE J1930 (Electrical/Electronic Systems Diagnostic Terms)
- ISO 26262 (Safety for body control systems)
- AFS (Adaptive Front-lighting System) standards
- HVAC System Design Guidelines
- Bosch Automotive Handbook (Body Electronics)

## 🎯 Study Goals

- [ ] Design door lock control with selective unlocking
- [ ] Implement window anti-pinch protection
- [ ] Understand Matrix LED masking algorithm
- [ ] Design HVAC PID control for target temperature
- [ ] Implement memory seat profiles with EEPROM storage
- [ ] Create keyless entry authentication flow
- [ ] Integrate body control with CAN network
