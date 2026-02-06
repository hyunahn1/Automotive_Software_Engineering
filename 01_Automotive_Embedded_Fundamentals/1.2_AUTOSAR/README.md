# 1.2 AUTOSAR

**AUTOSAR** (AUTomotive Open System ARchitecture) is a worldwide development partnership of vehicle manufacturers, suppliers, and other companies from the electronics, semiconductor, and software industries.

## 📋 Contents

### 1. AUTOSAR Concepts

- **AUTOSAR Layer Architecture**
  ```
  ┌─────────────────────────────────────┐
  │     Application Layer (SWC)         │
  ├─────────────────────────────────────┤
  │  Runtime Environment (RTE)          │
  ├─────────────────────────────────────┤
  │     Basic Software (BSW)            │
  │  ┌───────────────────────────────┐  │
  │  │ Services Layer                │  │
  │  ├───────────────────────────────┤  │
  │  │ ECU Abstraction Layer         │  │
  │  ├───────────────────────────────┤  │
  │  │ MCAL (Microcontroller         │  │
  │  │  Abstraction Layer)           │  │
  │  └───────────────────────────────┘  │
  ├─────────────────────────────────────┤
  │    Microcontroller Hardware         │
  └─────────────────────────────────────┘
  ```

- **Classic AUTOSAR**
  - Static configuration at design time
  - Event-driven and time-triggered execution
  - Suitable for deeply embedded, safety-critical systems
  - **Application Layer**: Software Components (SWC)
  - **Runtime Environment**: Communication between SWCs
  - **Hardware Abstraction**: MCAL and ECU abstraction

- **Adaptive AUTOSAR**
  - Dynamic configuration and loading
  - Service-Oriented Architecture (SOA)
  - POSIX-based operating system (e.g., Linux)
  - C++ standard and modern design patterns
  - Suitable for high-performance computing (ADAS, autonomous driving)

### 2. AUTOSAR Components

- **Basic Software (BSW)**
  - Services Layer
    - Operating System
    - Communication services
    - Memory services (NvM)
    - Diagnostic services (Dcm, Dem)
    - ECU state management
  
  - ECU Abstraction Layer
    - I/O Hardware Abstraction
    - Communication Hardware Abstraction
    - Memory Hardware Abstraction
    - Onboard Device Abstraction
  
  - Complex Drivers (if needed)
    - Direct hardware access for specific requirements

- **ECU Abstraction Layer (MCAL within AUTOSAR context)**
  - **MCAL (Microcontroller Abstraction Layer)**
    - Port Driver
    - DIO (Digital I/O) Driver
    - ADC Driver
    - PWM Driver
    - GPT (General Purpose Timer)
    - WDG (Watchdog)
    - SPI, I2C, UART drivers
    - CAN, LIN, FlexRay drivers
    - Flash/EEPROM drivers

- **RTE (Runtime Environment)**
  - Generated code based on SWC configuration
  - Provides API for inter-SWC communication
  - Port-based communication abstraction
  - Synchronous and asynchronous communication
  - Sender-Receiver and Client-Server patterns

- **ARXML (AUTOSAR XML)**
  - ECU configuration files
  - System description
  - Software component description
  - Standardized exchange format
  - Tool interoperability

- **Code Generation Tools**
  - RTE Generator
  - BSW configuration tools
  - Vector DaVinci Configurator
  - EB tresos Studio
  - MATLAB/Simulink with Embedded Coder

### 3. Software Components

- **SWC (Software Component)**
  - Atomic software units
  - Application logic implementation
  - Hardware-independent
  - Communication via ports only

- **Port (Provide, Require)**
  - **Provide Port**: Offers interface/data
  - **Require Port**: Needs interface/data
  - Interface types:
    - Sender-Receiver Interface (data-oriented)
    - Client-Server Interface (operation-oriented)
    - Mode Switch Interface
    - Parameter Interface
    - NV (Non-Volatile) Data Interface

- **Communication (Send, Receive)**
  - Sender-Receiver patterns
    - Implicit send/receive
    - Explicit send/receive
    - Queued vs. unqueued
  - Client-Server patterns
    - Synchronous calls
    - Asynchronous calls with callback

- **ECU Description & System Description**
  - **ECU Extract**: Configuration for single ECU
  - **System Description**: Multi-ECU system view
  - Mapping of SWCs to ECUs
  - Communication matrix
  - Signal routing

### 4. AUTOSAR Modules

- **Com (Communication Stack)**
  - Upper layer communication management
  - Signal packing/unpacking
  - Transmission mode management
  - Gateway functionality
  - Endianness conversion

- **PduR (Protocol Data Unit Router)**
  - Routing PDUs between modules
  - Fan-in / Fan-out functionality
  - Multi-destination routing
  - Buffer management

- **CanIf, CanTp, LinIf**
  - **CanIf (CAN Interface)**
    - Abstraction of CAN controller
    - Transmit confirmation
    - Receive indication
  - **CanTp (CAN Transport Protocol)**
    - Segmentation and reassembly
    - ISO 15765-2 implementation
    - Flow control
  - **LinIf (LIN Interface)**
    - LIN frame handling
    - Schedule table execution
    - Checksum calculation

- **Dem (Diagnostic Event Manager)**
  - Event storage and management
  - Fault memory management
  - Debouncing and filtering
  - Event callback notifications
  - Freeze frame data

- **Dcm (Diagnostic Communication Manager)**
  - UDS (Unified Diagnostic Services) protocol handler
  - Session management
  - Security access
  - Routine control
  - Data identifier services (ReadDataByID, WriteDataByID)

## 🔑 Key Concepts

- **SWC**: Software Component - atomic application logic unit
- **RTE**: Runtime Environment - middleware layer for SWC communication
- **BSW**: Basic Software - standardized low-level software stack
- **MCAL**: Microcontroller Abstraction Layer - hardware-specific drivers
- **ARXML**: XML-based configuration format for AUTOSAR

## 💡 Practical Examples

### Example 1: Sender-Receiver Communication
```c
/* Sender SWC */
void SenderRunnable(void)
{
    uint8 speed = GetCurrentSpeed();
    Rte_Write_P_Speed_speed(speed);  // Generated RTE API
}

/* Receiver SWC */
void ReceiverRunnable(void)
{
    uint8 receivedSpeed;
    Rte_Read_P_Speed_speed(&receivedSpeed);  // Generated RTE API
    DisplaySpeed(receivedSpeed);
}
```

### Example 2: Diagnostic Event Reporting
```c
/* Report DTC when overvoltage detected */
if (voltage > THRESHOLD)
{
    Dem_SetEventStatus(DemEventId_Overvoltage, DEM_EVENT_STATUS_FAILED);
}
```

### Example 3: CAN Message Transmission
```
Application (SWC) 
    ↓ [Rte_Send]
RTE 
    ↓
COM Module (signal packing)
    ↓
PduR (routing)
    ↓
CanIf (interface)
    ↓
CAN Driver (MCAL)
    ↓
CAN Controller Hardware
```

## 📚 References

- [AUTOSAR Official Website](https://www.autosar.org/)
- AUTOSAR Specification Documents (Classic Platform)
- AUTOSAR Specification Documents (Adaptive Platform)
- Vector AUTOSAR Academy
- EB tresos Documentation

## 🎯 Study Goals

- [ ] Understand Classic vs Adaptive AUTOSAR differences
- [ ] Explain AUTOSAR layered architecture
- [ ] Describe RTE generation process
- [ ] Configure basic SWCs with ports
- [ ] Understand COM stack message flow
- [ ] Work with ARXML files
- [ ] Implement diagnostic event reporting
