# 7.1 Vector Toolchain

Vector provides industry-standard tools for automotive software development, testing, and analysis. This section covers the most widely used tools.

## 📋 Contents

### 1. CANoe

**CANoe** (CAN open environment) is a comprehensive development and testing tool for ECU networks.

#### Key Features
- Multi-bus support (CAN, LIN, FlexRay, Ethernet, MOST)
- Simulation of complete vehicle networks
- Real-time analysis and logging
- Test automation
- Diagnostic services (UDS, OBD)
- Integration with MATLAB/Simulink

#### Use Cases
- **ECU Integration Testing**: Test ECU in simulated vehicle network
- **Bus Analysis**: Monitor and analyze communication
- **Residual Bus Simulation**: Simulate other ECUs for single-ECU testing
- **Gateway Testing**: Test message routing and filtering
- **Diagnostics Development**: Implement and test UDS services

#### CANoe Project Structure
```
CANoe Project
├── Databases (.dbc, .ldf, .arxml)
├── Simulation Setup (.can file)
├── CAPL Programs (.can files)
├── Panel Designs (.xvp)
├── Test Configurations (.tst, .tbc)
└── Logging Configuration
```

### 2. CANalyzer

**CANalyzer** is primarily for analysis and monitoring (no simulation/testing features like CANoe).

#### Key Features
- Real-time bus monitoring
- Message decoding (using DBC files)
- Statistics and logging
- Trace window with filtering
- Graphics window for signal visualization
- Measurement setup

#### Use Cases
- **Bus Monitoring**: Observe live CAN/LIN traffic
- **Signal Analysis**: Decode and visualize signals
- **Issue Diagnosis**: Identify communication errors
- **Log File Analysis**: Replay and analyze recorded data

#### Trace Window Features
- Display all messages with timestamps
- Filter by CAN ID, signal, value
- Color coding for message types
- Export to CSV, ASC formats

### 3. CANape

**CANape** is for ECU calibration, measurement, and diagnostics.

#### Key Features
- XCP/CCP protocol support
- Flash programming
- Measurement data acquisition (DAQ)
- Calibration parameter modification
- Data logging and visualization
- ASAM MCD-3 MC (A2L file format)

#### Use Cases
- **ECU Calibration**: Tune engine parameters in real-time
- **Measurement**: Record internal ECU variables
- **Flash Programming**: Update ECU firmware
- **Diagnostic Testing**: Execute UDS services
- **Data Analysis**: Oscilloscope, 2D/3D maps

#### Typical Workflow
```
1. Load A2L file (ECU description)
2. Connect to ECU via XCP on CAN/Ethernet
3. Measure internal signals (e.g., actual AFR, ignition timing)
4. Modify calibration parameters (e.g., fuel map, timing table)
5. Flash new application software
6. Log measurement data for analysis
```

### 4. CAPL Scripting

**CAPL** (CAN Access Programming Language) is C-like scripting for CANoe/CANalyzer.

#### CAPL Structure
```capl
variables
{
  // Global variables
  message EngineData msg_engine;
  int engine_rpm = 0;
}

on start
{
  // Initialization
  write("CAPL script started");
  setTimer(updateTimer, 100);  // 100 ms timer
}

on message EngineData
{
  // Triggered when EngineData message received
  engine_rpm = this.EngineSpeed;
  write("Engine RPM: %d", engine_rpm);
}

on timer updateTimer
{
  // Periodic task every 100 ms
  if (engine_rpm > 5000)
  {
    // Send warning message
    message WarningMsg warning;
    warning.WarningType = 0x01;  // Overspeed
    output(warning);
  }
  
  setTimer(updateTimer, 100);  // Restart timer
}

on key 'a'
{
  // Triggered when 'a' key pressed
  write("Accelerator pressed");
  msg_engine.ThrottlePosition = 80;
  output(msg_engine);
}
```

#### Common CAPL Functions
```capl
// Output message
output(message_name);

// Set timer
setTimer(timer_name, duration_ms);

// Cancel timer
cancelTimer(timer_name);

// Write to output window
write("text %d", variable);

// Get system time
long time = timeNow();

// Set signal value
$SignalName = value;

// Get signal value
value = $SignalName;

// Trigger event
trigger(event_name);
```

#### Example: CAN Message Generator
```capl
variables
{
  message EngineData msg;
  int counter = 0;
}

on start
{
  setTimer(sendTimer, 10);  // Send every 10 ms
}

on timer sendTimer
{
  msg.EngineSpeed = 1000 + (counter % 5000);  // Varying RPM
  msg.ThrottlePosition = 50 + (counter % 50);
  msg.CoolantTemp = 90;
  
  output(msg);
  
  counter++;
  setTimer(sendTimer, 10);
}
```

### 5. vTESTstudio

**vTESTstudio** is for automated test case creation and execution.

#### Key Features
- Graphical test case editor
- Test sequence design (drag-and-drop)
- Data-driven testing (CSV, Excel)
- Automatic report generation
- Integration with CANoe
- Compliance with ISTQB, ISO 26262

#### Test Structure
```
Test Module
├── Test Setup (Initialization)
├── Test Cases
│   ├── Test Case 1: ECU Power-Up
│   │   ├── Precondition: ECU off
│   │   ├── Test Steps: Apply power, wait, check response
│   │   └── Verification: Check boot message received
│   ├── Test Case 2: Send Message
│   └── Test Case 3: Diagnostic Service
└── Test Cleanup (Finalization)
```

#### Example Test Case
```
Test Case: UDS Read DTC
  1. Wait for ECU startup (2 seconds)
  2. Send diagnostic session control (extended session)
  3. Wait for positive response
  4. Send read DTC request (service 0x19)
  5. Wait for response
  6. Verify: Response contains expected DTCs
  7. Pass/Fail verdict
```

## 🔑 Key Concepts

- **CANoe**: Complete development and test environment
- **CANalyzer**: Analysis and monitoring tool
- **CANape**: Calibration and measurement tool
- **CAPL**: Scripting language for automation
- **vTESTstudio**: Automated test case management
- **DBC**: CAN database file format

## 💡 Practical Example

```capl
/* CAPL Script: Automatic Brake Test */
variables
{
  message BrakeRequest brakeMsg;
  message BrakeStatus statusMsg;
  int test_passed = 0;
}

on start
{
  write("=== Brake ECU Test Started ===");
  setTimer(testTimer, 1000);  // Start test after 1 sec
}

on timer testTimer
{
  // Send brake request (50% pressure)
  brakeMsg.PressureRequest = 50;
  output(brakeMsg);
  
  write("Sent brake request: 50%");
  
  // Wait for response
  setTimer(checkTimer, 100);
}

on message BrakeStatus
{
  // Check if brake applied correctly
  if (this.ActualPressure >= 45 && this.ActualPressure <= 55)
  {
    write("Test PASSED: Brake pressure correct (%d)", this.ActualPressure);
    test_passed = 1;
  }
  else
  {
    write("Test FAILED: Brake pressure incorrect (%d)", this.ActualPressure);
    test_passed = 0;
  }
  
  // Generate test report
  TestModuleExecution_GenerateReport();
}

on timer checkTimer
{
  if (!test_passed)
  {
    write("Test FAILED: No response from brake ECU");
  }
}
```

## 📚 References

- [Vector CANoe User Manual](https://www.vector.com/canoe)
- [Vector CANape User Manual](https://www.vector.com/canape)
- [CAPL Programming Guide](https://www.vector.com/capl)
- [vTESTstudio Documentation](https://www.vector.com/vteststudio)

## 🎯 Study Goals

- [ ] Set up CANoe simulation environment
- [ ] Write CAPL scripts for message generation and testing
- [ ] Use CANalyzer for bus analysis
- [ ] Calibrate ECU parameters with CANape
- [ ] Create automated test cases in vTESTstudio
- [ ] Analyze CAN logs and troubleshoot issues
