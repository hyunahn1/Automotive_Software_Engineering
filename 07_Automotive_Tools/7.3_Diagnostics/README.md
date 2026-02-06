# 7.3 Diagnostics

Automotive diagnostics enable communication with ECUs for fault identification, testing, and calibration. UDS (Unified Diagnostic Services) is the primary protocol.

## 📋 Contents

### 1. UDS (Unified Diagnostic Services - ISO 14229)

**UDS** is the standard diagnostic protocol for automotive ECUs, defined in ISO 14229.

#### Diagnostic Sessions
- **Default Session (0x01)**: Basic diagnostics (read DTCs, read data)
- **Programming Session (0x02)**: Flash programming, firmware update
- **Extended Diagnostic Session (0x03)**: Advanced diagnostics, actuator tests
- **Safety System Diagnostic Session (0x04)**: Safety-critical system diagnostics

```c
/* Enter Extended Diagnostic Session */
uint8_t request[] = {0x10, 0x03};  // Service 0x10, session 0x03
uint8_t response[2];

DiagnosticRequest(request, 2, response);

// Response: 0x50 0x03 (Positive response)
```

#### Key UDS Services

**0x10 - Diagnostic Session Control**
```c
Request:  [0x10] [Session Type]
Response: [0x50] [Session Type] [Session Parameters]
```

**0x11 - ECU Reset**
```c
Request:  [0x11] [Reset Type]
          0x01 = Hard Reset
          0x02 = Key Off/On Reset
          0x03 = Soft Reset
Response: [0x51] [Reset Type]
```

**0x14 - Clear Diagnostic Information**
```c
Request:  [0x14] [DTC Group (3 bytes)]
          0xFFFFFF = Clear all DTCs
Response: [0x54]
```

**0x19 - Read DTC Information**
```c
Request:  [0x19] [Sub-function]
          0x01 = Report number of DTCs
          0x02 = Report DTC by status mask
          0x04 = Report DTC snapshot data
Response: [0x59] [Sub-function] [DTC data]
```

**0x22 - Read Data By Identifier**
```c
Request:  [0x22] [Data ID (2 bytes)]
          0xF190 = VIN (Vehicle Identification Number)
          0xF186 = Active diagnostic session
Response: [0x62] [Data ID] [Data]
```

**0x27 - Security Access**
```c
// Step 1: Request seed
Request:  [0x27] [0x01]  // Request seed
Response: [0x67] [0x01] [Seed (4 bytes)]

// Step 2: Send key (calculated from seed)
Request:  [0x27] [0x02] [Key (4 bytes)]
Response: [0x67] [0x02]  // Access granted
```

**0x2E - Write Data By Identifier**
```c
Request:  [0x2E] [Data ID] [Data]
Response: [0x6E] [Data ID]
```

**0x31 - Routine Control**
```c
Request:  [0x31] [Sub-function] [Routine ID (2 bytes)] [Parameters]
          0x01 = Start routine
          0x02 = Stop routine
          0x03 = Request routine results
Response: [0x71] [Sub-function] [Routine ID] [Results]

// Example: Actuator test (horn)
Request:  [0x31] [0x01] [0xF0 0x01]  // Start horn test
Response: [0x71] [0x01] [0xF0 0x01]  // Horn test started
```

**0x34/0x36/0x37 - Flash Programming**
```c
// 1. Request Download
Request:  [0x34] [Compression/Encryption] [Address] [Size]
Response: [0x74] [Max block length]

// 2. Transfer Data
Request:  [0x36] [Block counter] [Data block]
Response: [0x76] [Block counter]

// 3. Request Transfer Exit
Request:  [0x37]
Response: [0x77]
```

#### Negative Response Codes (NRC)
```c
0x10 = General Reject
0x11 = Service Not Supported
0x12 = Sub-function Not Supported
0x13 = Incorrect Message Length
0x22 = Conditions Not Correct
0x24 = Request Sequence Error
0x31 = Request Out Of Range
0x33 = Security Access Denied
0x35 = Invalid Key
0x78 = Response Pending (wait for long operation)
```

### 2. OBD-II Protocols

**OBD-II** (On-Board Diagnostics II) is mandatory for emission-related diagnostics in the US and many other countries.

#### OBD-II Services (Modes)
- **Mode 01**: Request current powertrain diagnostic data
- **Mode 02**: Request freeze frame data
- **Mode 03**: Request emission-related DTCs
- **Mode 04**: Clear DTCs and stored values
- **Mode 05**: O2 sensor monitoring test results
- **Mode 06**: On-board monitoring test results
- **Mode 07**: Request pending DTCs
- **Mode 09**: Request vehicle information (VIN, calibration ID)
- **Mode 0A**: Request permanent DTCs

#### OBD-II PIDs (Parameter IDs)
```c
// Mode 01 - Current data
0x00 = PIDs supported [01-20]
0x04 = Calculated engine load (%)
0x05 = Engine coolant temperature (°C)
0x0C = Engine RPM
0x0D = Vehicle speed (km/h)
0x11 = Throttle position (%)
0x2F = Fuel tank level (%)
0x51 = Fuel type

// Mode 09 - Vehicle information
0x02 = VIN (Vehicle Identification Number)
```

#### OBD-II DTC Format
```
Format: [Letter] [Digit] [Digit] [Digit] [Digit]

Letter:
  P = Powertrain
  C = Chassis
  B = Body
  U = Network

First Digit:
  0 = Generic (SAE defined)
  1 = Manufacturer specific

Examples:
  P0300 = Random/Multiple Cylinder Misfire Detected
  P0420 = Catalyst System Efficiency Below Threshold
  C0035 = Left Front Wheel Speed Sensor Circuit
  B0001 = Driver Airbag Circuit
  U0100 = Lost Communication with ECM/PCM
```

### 3. ODX (Open Diagnostic Data Exchange)

**ODX** is an XML-based format for describing diagnostic data, standardized in ISO 22901.

#### ODX Structure
```xml
<ODX>
  <DIAG-LAYER-CONTAINER>
    <BASE-VARIANTS>
      <ECU-VARIANT>
        <DIAG-COMMS>
          <DIAG-SERVICE> <!-- UDS Service -->
            <SERVICE-ID>0x22</SERVICE-ID> <!-- Read Data -->
            <PARAMS>
              <PARAM>
                <SHORT-NAME>DataIdentifier</SHORT-NAME>
                <BYTE-POSITION>1</BYTE-POSITION>
                <DOP-REF>DOP_DataID</DOP-REF>
              </PARAM>
            </PARAMS>
          </DIAG-SERVICE>
        </DIAG-COMMS>
        
        <DIAG-DATA-DICTIONARY-SPEC>
          <DATA-OBJECT-PROPS>
            <DATA-OBJECT-PROP ID="DOP_VIN">
              <PHYSICAL-TYPE>STRING</PHYSICAL-TYPE>
              <LENGTH>17</LENGTH>
            </DATA-OBJECT-PROP>
          </DATA-OBJECT-PROPS>
        </DIAG-DATA-DICTIONARY-SPEC>
      </ECU-VARIANT>
    </BASE-VARIANTS>
  </DIAG-LAYER-CONTAINER>
</ODX>
```

#### Benefits of ODX
- Standardized diagnostic description
- Tool interoperability (CANoe, CANape, ODX Studio)
- Automatic test generation
- Documentation generation
- Variant management

## 🔑 Key Concepts

- **UDS**: Unified Diagnostic Services (ISO 14229)
- **OBD-II**: On-Board Diagnostics (emissions monitoring)
- **DTC**: Diagnostic Trouble Code
- **PID**: Parameter ID (OBD-II data identifier)
- **ODX**: Open Diagnostic Data Exchange (XML format)
- **Security Access**: Authentication for protected diagnostics

## 💡 Practical Examples

### Example 1: Read VIN
```c
void ReadVIN(void)
{
    uint8_t request[] = {0x22, 0xF1, 0x90};  // Service 0x22, DID 0xF190
    uint8_t response[20];
    
    DiagnosticRequest(request, 3, response);
    
    // Response: [0x62] [0xF1] [0x90] [VIN (17 bytes)]
    if (response[0] == 0x62)
    {
        char vin[18];
        memcpy(vin, &response[3], 17);
        vin[17] = '\0';
        printf("VIN: %s\n", vin);
    }
}
```

### Example 2: Clear DTCs
```c
void ClearDTCs(void)
{
    uint8_t request[] = {0x14, 0xFF, 0xFF, 0xFF};  // Clear all DTCs
    uint8_t response[2];
    
    DiagnosticRequest(request, 4, response);
    
    if (response[0] == 0x54)
    {
        printf("DTCs cleared successfully\n");
    }
}
```

### Example 3: Security Access (Seed-Key)
```c
uint32_t CalculateKey(uint32_t seed)
{
    // Proprietary algorithm (example: simple XOR)
    // Real implementation uses cryptographic algorithms
    uint32_t key = seed ^ 0xDEADBEEF;
    return key;
}

bool UnlockECU(void)
{
    uint8_t request[6];
    uint8_t response[10];
    
    // Step 1: Request seed
    request[0] = 0x27;
    request[1] = 0x01;
    DiagnosticRequest(request, 2, response);
    
    if (response[0] != 0x67)
        return false;
    
    // Extract seed
    uint32_t seed = (response[2] << 24) | (response[3] << 16) | 
                    (response[4] << 8) | response[5];
    
    // Step 2: Calculate and send key
    uint32_t key = CalculateKey(seed);
    request[0] = 0x27;
    request[1] = 0x02;
    request[2] = (key >> 24) & 0xFF;
    request[3] = (key >> 16) & 0xFF;
    request[4] = (key >> 8) & 0xFF;
    request[5] = key & 0xFF;
    
    DiagnosticRequest(request, 6, response);
    
    return (response[0] == 0x67);  // Access granted
}
```

### Example 4: Flash Programming Sequence
```c
void FlashProgramming(uint8_t* firmware, uint32_t size)
{
    // 1. Enter programming session
    EnterProgrammingSession();
    
    // 2. Security access
    if (!UnlockECU())
    {
        printf("Security access failed\n");
        return;
    }
    
    // 3. Request download
    RequestDownload(0x00100000, size);
    
    // 4. Transfer data in blocks
    uint32_t offset = 0;
    uint8_t block_counter = 1;
    
    while (offset < size)
    {
        uint16_t block_size = (size - offset > 256) ? 256 : (size - offset);
        TransferData(block_counter, &firmware[offset], block_size);
        offset += block_size;
        block_counter++;
    }
    
    // 5. Request transfer exit
    RequestTransferExit();
    
    // 6. Routine control: Check programming dependencies
    RoutineControl(0x01, 0xFF00);  // Start check
    
    // 7. ECU reset
    ECUReset(0x01);  // Hard reset
    
    printf("Flash programming completed\n");
}
```

## 📚 References

- ISO 14229 (Unified Diagnostic Services)
- ISO 15765 (Diagnostic Communication over CAN)
- SAE J1979 (OBD-II Diagnostic Test Modes)
- ISO 22901 (ODX - Open Diagnostic Data Exchange)
- Vector Diagnostic Protocol Data (ODX) specification

## 🎯 Study Goals

- [ ] Understand UDS service structure and common services
- [ ] Implement diagnostic requests (read DTC, read data, etc.)
- [ ] Design security access (seed-key) algorithm
- [ ] Understand OBD-II PIDs and DTCs
- [ ] Create ODX diagnostic description files
- [ ] Test diagnostics with CANoe/CANape
- [ ] Implement flash programming sequence
