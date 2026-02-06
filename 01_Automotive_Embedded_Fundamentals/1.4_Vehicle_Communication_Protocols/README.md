# 1.4 Vehicle Communication Protocols

Modern vehicles use multiple communication protocols to connect ECUs, sensors, and actuators. Each protocol is optimized for specific requirements like speed, cost, reliability, and safety.

## 📋 Contents

### 1. CAN & CAN-FD

**CAN (Controller Area Network)** is the most widely used automotive communication protocol.

#### CAN (Controller Area Network)

- **CAN Bus Topology & Frame Structure**
  - Two-wire differential bus (CAN_H, CAN_L)
  - Linear bus topology with termination resistors (120Ω)
  - Multi-master broadcast network
  - Message-based communication (no node addressing)

  **Standard CAN Frame:**
  ```
  SOF | Identifier (11-bit) | RTR | Control | Data (0-8 bytes) | CRC | ACK | EOF
  ```
  
  **Extended CAN Frame:**
  ```
  SOF | Identifier (29-bit) | RTR | Control | Data (0-8 bytes) | CRC | ACK | EOF
  ```

- **Arbitration & Error Handling**
  - **CSMA/CD+AMP** (Carrier Sense Multiple Access / Collision Detection + Arbitration on Message Priority)
  - Non-destructive bitwise arbitration
  - Lower identifier = higher priority
  - Automatic retransmission on error
  
  **Error Types:**
  - Bit Error
  - Stuff Error
  - CRC Error
  - Form Error
  - Acknowledgement Error

- **Bit Timing & Termination**
  - Bit time segments: Sync_Seg, Prop_Seg, Phase_Seg1, Phase_Seg2
  - Sample point typically at 75-87.5% of bit time
  - Synchronization Jump Width (SJW)
  - Bus termination: 120Ω resistors at both ends

- **CAN Database (DBC Files)**
  - Message definitions (ID, length, cycle time)
  - Signal definitions (start bit, length, endianness)
  - Value tables and scaling (physical vs raw values)
  - Environment variables
  - Network nodes
  
  Example:
  ```dbc
  BO_ 512 EngineData: 8 ECU_Engine
   SG_ EngineSpeed : 0|16@1+ (0.25,0) [0|16383.75] "rpm" ECU_Dashboard
   SG_ EngineTemp : 16|8@1+ (1,-40) [-40|215] "degC" ECU_Dashboard
  ```

#### CAN-FD (CAN with Flexible Data-rate)

- **Features**
  - Backward compatible with classical CAN (arbitration phase)
  - Up to 64 bytes data payload (vs 8 bytes in CAN)
  - Faster data phase (up to 5 Mbps or more)
  - Improved CRC algorithm
  - Reduced protocol overhead

- **Frame Structure**
  ```
  Arbitration Phase (Classical CAN speed: 500 kbps)
      ↓
  FDF, BRS bits
      ↓
  Data Phase (Higher speed: 2-5 Mbps, up to 64 bytes)
      ↓
  CRC (improved polynomial)
      ↓
  ACK, EOF
  ```

- **Use Cases**
  - Firmware updates (larger payloads)
  - Camera data preview
  - Enhanced diagnostics
  - XCP measurement and calibration

### 2. LIN (Local Interconnect Network)

**LIN** is a low-cost, low-speed serial communication protocol for non-critical body control functions.

- **Master/Slave Architecture**
  - Single master node (typically body control module)
  - Up to 16 slave nodes
  - Master initiates all communication
  - Slaves respond when addressed

- **Schedule Table**
  - Master follows predefined schedule
  - Time-triggered frame transmission
  - Frame slots with fixed or dynamic timing
  - Sleep/wakeup scheduling

- **LIN Frame Structure**
  ```
  Break | Sync | ID | Data (1-8 bytes) | Checksum
  ```
  - Break field: Wakeup and synchronization
  - Sync byte: 0x55 (for baud rate detection)
  - Protected identifier (ID + parity)
  - Classical or enhanced checksum

- **Use Cases**
  - Window lifters
  - Mirror adjustment
  - Seat controls
  - Climate control actuators
  - Door locks
  - Interior lighting

### 3. FlexRay (Time-Triggered)

**FlexRay** is a high-speed, deterministic, fault-tolerant protocol for safety-critical applications.

- **Key Features**
  - Dual-channel redundancy (optional)
  - Up to 10 Mbps per channel
  - Time-triggered and event-triggered communication
  - Deterministic latency
  - Fault tolerance

- **Communication Cycle**
  ```
  Static Segment | Dynamic Segment | Symbol Window | Network Idle Time
  ```
  - **Static Segment**: Time-triggered, fixed slots (safety-critical messages)
  - **Dynamic Segment**: Event-triggered, flexible slots (non-critical messages)
  - **Symbol Window**: Network management
  - **NIT**: Clock synchronization

- **Use Cases**
  - X-by-Wire systems (steer-by-wire, brake-by-wire)
  - Advanced chassis control
  - Active safety systems
  - Drivetrain control

- **Status**
  - Legacy protocol (new designs rare)
  - Being replaced by Automotive Ethernet in many applications

### 4. Automotive Ethernet

**Automotive Ethernet** is becoming the backbone for high-bandwidth applications like ADAS, infotainment, and zonal architectures.

- **100BASE-T1 & 1000BASE-T1**
  - Single twisted pair (vs 4 pairs in standard Ethernet)
  - 100 Mbps (100BASE-T1) for lower bandwidth needs
  - 1 Gbps (1000BASE-T1) for cameras, ADAS
  - 10 Gbps (under development)

- **TSN (Time-Sensitive Networking)**
  - IEEE 802.1 standards for real-time Ethernet
  - Time synchronization (802.1AS - gPTP)
  - Traffic shaping (802.1Qbv - Time-Aware Shaper)
  - Frame preemption (802.1Qbu)
  - Seamless redundancy (802.1CB)
  - Deterministic latency for critical data

- **Protocols over Ethernet**
  - **TCP/IP**: Diagnostics, infotainment
  - **UDP/IP**: Streaming data
  - **SOME/IP**: Service-oriented communication (AUTOSAR Adaptive)
  - **DoIP**: Diagnostics over IP (ISO 13400)
  - **AVB/TSN**: Audio/video and real-time data

- **Use Cases**
  - Camera data (surround view, ADAS)
  - LIDAR and radar sensor data
  - Central gateway communication
  - Zonal architecture backbone
  - Software updates (OTA)
  - In-vehicle network (IVN) backbone

### 5. MOST (Media Oriented Systems Transport)

**MOST** is a high-speed multimedia network for infotainment systems.

- **Features**
  - Up to 150 Mbps (MOST150)
  - Ring topology (fiber optic or unshielded twisted pair)
  - Synchronous (streaming) and asynchronous (packet) data
  - Isochronous channels for audio/video

- **Use Cases**
  - Premium audio systems
  - Rear-seat entertainment
  - Navigation with video
  - Multi-channel audio distribution

- **Status**
  - Being replaced by Automotive Ethernet
  - Legacy systems in premium vehicles

## 📊 Protocol Comparison

| Protocol       | Speed          | Topology       | Cost | Typical Use Case          |
|----------------|----------------|----------------|------|---------------------------|
| CAN            | 1 Mbps         | Bus            | Low  | Powertrain, Body          |
| CAN-FD         | 5 Mbps (data)  | Bus            | Low  | Enhanced diagnostics      |
| LIN            | 20 kbps        | Bus            | Very Low | Simple actuators      |
| FlexRay        | 10 Mbps        | Bus/Star       | High | X-by-Wire (legacy)        |
| Automotive Ethernet | 100 Mbps - 1 Gbps | Star/Daisy-chain | Medium | ADAS, Zonal, Gateway |
| MOST           | 150 Mbps       | Ring           | High | Infotainment (legacy)     |

## 🔑 Key Concepts

- **CAN**: Multi-master, message-based, arbitration by priority
- **CAN-FD**: Increased payload and speed for data phase
- **LIN**: Single-master, schedule-driven, low-cost
- **FlexRay**: Time-triggered, dual-channel, deterministic
- **Automotive Ethernet**: High bandwidth, TSN for real-time, scalable
- **DBC**: Database format for CAN message and signal definitions

## 💡 Practical Examples

### Example 1: CAN Message Transmission
```c
/* Transmit engine speed on CAN */
Can_PduType pdu;
uint8 data[8] = {0};
uint16 rpm = GetEngineSpeed();

/* Pack RPM into CAN frame (LSB first) */
data[0] = rpm & 0xFF;
data[1] = (rpm >> 8) & 0xFF;

pdu.id = 0x200;  /* Message ID */
pdu.length = 8;
pdu.sdu = data;

Can_Write(CanHwChannel_0, &pdu);
```

### Example 2: LIN Schedule Table
```c
/* Master schedule table */
LIN_Schedule[] = {
    {Frame_ID_0x01, 10ms},  /* Wiper command */
    {Frame_ID_0x02, 20ms},  /* Mirror position */
    {Frame_ID_0x10, 50ms},  /* Window status */
    {Frame_ID_0x11, 100ms}, /* Door lock status */
};
```

### Example 3: Ethernet SOME/IP Service Discovery
```cpp
// Service offering (provider ECU)
ServiceOffering cameraService;
cameraService.serviceId = 0x1234;
cameraService.instanceId = 0x5678;
cameraService.majorVersion = 1;
cameraService.minorVersion = 0;
serviceDiscovery.offerService(cameraService);

// Service subscription (consumer ECU)
serviceDiscovery.findService(0x1234, foundCallback);
```

## 📚 References

- ISO 11898 (CAN Protocol)
- ISO 17458 (FlexRay)
- ISO 17987 (LIN)
- IEEE 802.1 (Ethernet TSN)
- ISO 13400 (DoIP - Diagnostics over IP)
- Vector CANdb++ (DBC file format)

## 🎯 Study Goals

- [ ] Understand CAN arbitration and error handling
- [ ] Parse and create DBC files
- [ ] Explain CAN-FD benefits over classical CAN
- [ ] Design LIN schedule tables
- [ ] Compare FlexRay static vs dynamic segments
- [ ] Understand TSN mechanisms for real-time Ethernet
- [ ] Select appropriate protocol for given use case
