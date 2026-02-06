# 6.2 Vehicle Security Mechanisms

This section covers technical security mechanisms to protect vehicles from cyber attacks.

## 📋 Contents

### 1. SecOC (Secure Onboard Communication)

**SecOC** (Secure Onboard Communication) provides message authentication for CAN, LIN, FlexRay, and Ethernet.

#### Purpose
- Authenticate sender of message
- Detect message tampering
- Prevent replay attacks
- Required for safety-critical messages in modern vehicles

#### How SecOC Works
```
Message Data → [CMAC] → Message Authentication Code (MAC)
               using shared key

Transmitted Frame:
[ Message ID | Data | MAC | Freshness Value ]
```

**Components:**
- **MAC (Message Authentication Code)**: Cryptographic hash
- **Freshness Value**: Counter/timestamp to prevent replay
- **Shared Key**: Symmetric key stored securely in ECUs

#### SecOC Process

**Sender:**
1. Prepare message data
2. Add freshness value (counter)
3. Calculate MAC using CMAC-AES
4. Append MAC to message
5. Transmit

**Receiver:**
1. Receive message with MAC
2. Extract freshness value
3. Calculate expected MAC
4. Compare with received MAC
5. Accept if match, reject if mismatch

```c
/* Simplified SecOC implementation */
#define MAC_LENGTH 8  // bytes

void SecOC_Transmit(uint8_t* message, uint16_t length)
{
    static uint32_t freshness_counter = 0;
    uint8_t mac[MAC_LENGTH];
    
    // Increment freshness
    freshness_counter++;
    
    // Calculate MAC
    uint8_t auth_data[length + 4];
    memcpy(auth_data, message, length);
    memcpy(auth_data + length, &freshness_counter, 4);
    
    CMAC_AES(auth_data, length + 4, shared_key, mac);
    
    // Append MAC and freshness to message
    uint8_t secured_message[length + MAC_LENGTH + 4];
    memcpy(secured_message, message, length);
    memcpy(secured_message + length, mac, MAC_LENGTH);
    memcpy(secured_message + length + MAC_LENGTH, &freshness_counter, 4);
    
    // Transmit
    CAN_Transmit(secured_message, length + MAC_LENGTH + 4);
}

bool SecOC_Receive(uint8_t* secured_message, uint16_t length, uint8_t* message_out)
{
    uint16_t msg_length = length - MAC_LENGTH - 4;
    uint8_t received_mac[MAC_LENGTH];
    uint32_t received_freshness;
    
    // Extract components
    memcpy(message_out, secured_message, msg_length);
    memcpy(received_mac, secured_message + msg_length, MAC_LENGTH);
    memcpy(&received_freshness, secured_message + msg_length + MAC_LENGTH, 4);
    
    // Verify freshness (must be greater than last received)
    static uint32_t last_freshness = 0;
    if (received_freshness <= last_freshness)
    {
        // Replay attack detected
        return false;
    }
    
    // Calculate expected MAC
    uint8_t auth_data[msg_length + 4];
    memcpy(auth_data, message_out, msg_length);
    memcpy(auth_data + msg_length, &received_freshness, 4);
    
    uint8_t expected_mac[MAC_LENGTH];
    CMAC_AES(auth_data, msg_length + 4, shared_key, expected_mac);
    
    // Compare MACs
    if (memcmp(received_mac, expected_mac, MAC_LENGTH) == 0)
    {
        last_freshness = received_freshness;
        return true;  // Authentic message
    }
    else
    {
        return false;  // Authentication failed
    }
}
```

### 2. HSM (Hardware Security Module)

**HSM** provides secure key storage and cryptographic operations in hardware.

#### Purpose
- Secure key storage (keys never leave HSM)
- Cryptographic acceleration
- Random number generation
- Secure boot support
- Tamper detection

#### HSM Features
- **Secure Key Storage**: Keys stored in tamper-resistant memory
- **Crypto Acceleration**: AES, RSA, ECC, SHA hardware engines
- **True Random Number Generator (TRNG)**
- **Secure Boot**: Verify firmware signatures
- **Side-Channel Attack Protection**: Resistant to timing/power analysis

#### HSM Usage Examples
```c
/* Use HSM for signature verification */
bool HSM_VerifyFirmwareSignature(uint8_t* firmware, uint32_t length)
{
    uint8_t hash[32];
    uint8_t signature[256];
    
    // Calculate hash using HSM
    HSM_SHA256(firmware, length, hash);
    
    // Verify signature using private key in HSM
    // (Private key never leaves HSM)
    bool valid = HSM_RSA_Verify(hash, 32, signature, KEY_ID_FIRMWARE);
    
    return valid;
}

/* Use HSM for SecOC MAC calculation */
void HSM_CalculateMAC(uint8_t* data, uint16_t length, uint8_t* mac)
{
    // CMAC calculation using key stored in HSM
    HSM_CMAC_AES(data, length, KEY_ID_SECOC, mac);
}
```

#### Common HSM Chips
- **Infineon SLI97 / SLM97**: Used in automotive applications
- **NXP SJA1110**: Automotive secure switch with HSM
- **STMicroelectronics SPC58**: Automotive MCU with HSM

### 3. Secure Gateway & Firewalls

**Secure Gateway** protects vehicle networks from unauthorized access.

#### Gateway Functions
- **Network Segmentation**: Isolate critical networks
- **Message Filtering**: Block unauthorized messages
- **Intrusion Detection**: Detect anomalies
- **Secure Routing**: Route messages between domains

#### Firewall Rules Example
```c
/* CAN Gateway Firewall Rules */
typedef struct {
    uint32_t can_id;
    uint8_t allowed_source;  // Which ECU can send this message
    bool requires_auth;      // SecOC required?
} FirewallRule_t;

FirewallRule_t firewall_rules[] = {
    {0x100, ECU_ENGINE, true},      // Engine control - authenticated
    {0x200, ECU_BRAKE, true},       // Brake control - authenticated
    {0x300, ECU_BODY, false},       // Body control - not authenticated
    {0x7DF, ECU_EXTERNAL, false},   // OBD-II diagnostic request
};

bool Gateway_FilterMessage(uint32_t can_id, uint8_t source, bool authenticated)
{
    for (int i = 0; i < NUM_RULES; i++)
    {
        if (firewall_rules[i].can_id == can_id)
        {
            // Check source authorization
            if (firewall_rules[i].allowed_source != source)
                return false;  // Block
            
            // Check authentication requirement
            if (firewall_rules[i].requires_auth && !authenticated)
                return false;  // Block
            
            return true;  // Allow
        }
    }
    
    return false;  // Default deny
}
```

#### Intrusion Detection System (IDS)
- Monitor CAN bus traffic for anomalies
- Detect:
  - Unknown CAN IDs
  - Abnormal message rates
  - Malformed messages
  - Sequence violations

```c
/* Simple IDS example */
void IDS_MonitorCANBus(void)
{
    static uint32_t message_count[2048] = {0};  // Message counters
    
    CANMessage_t msg;
    if (CAN_Receive(&msg))
    {
        // Check if known CAN ID
        if (!IsKnownCANID(msg.id))
        {
            TriggerSecurityEvent(EVENT_UNKNOWN_CAN_ID, msg.id);
        }
        
        // Check message rate
        message_count[msg.id]++;
        if (message_count[msg.id] > RATE_THRESHOLD)
        {
            TriggerSecurityEvent(EVENT_EXCESSIVE_RATE, msg.id);
        }
        
        // Reset counters periodically (e.g., every 1 second)
    }
}
```

### 4. Defense-in-Depth Strategy

**Defense-in-Depth** uses multiple layers of security.

#### Security Layers
1. **Physical Security**: Tamper-resistant hardware, secure manufacturing
2. **Network Security**: Firewall, network segmentation
3. **Message Security**: SecOC authentication
4. **Application Security**: Input validation, secure coding
5. **Key Management**: HSM, secure key distribution
6. **Monitoring**: IDS, logging, incident response

#### Example Defense-in-Depth for OBD-II Port
```
Layer 1: Physical - Lock OBD-II port cover
Layer 2: Network - Gateway filters OBD-II messages
Layer 3: Authentication - Require PIN code for diagnostic access
Layer 4: Message - Authenticate critical diagnostic commands
Layer 5: Monitoring - Log all diagnostic accesses
Layer 6: Response - Alert security team on suspicious activity
```

## 🔑 Key Concepts

- **SecOC**: Secure Onboard Communication (message authentication)
- **HSM**: Hardware Security Module (secure key storage and crypto)
- **Gateway**: Network firewall and message router
- **IDS**: Intrusion Detection System
- **Defense-in-Depth**: Multiple layers of security

## 💡 Practical Example

```c
/* Complete Security Architecture Example */

// 1. HSM stores keys securely
uint8_t secoc_key_id = HSM_LoadKey("secoc_aes_key");

// 2. SecOC protects critical messages
void SendBrakeCommand(uint8_t brake_pressure)
{
    uint8_t message[1] = {brake_pressure};
    SecOC_Transmit(message, 1);  // Authenticated with HSM key
}

// 3. Gateway filters incoming messages
bool Gateway_ProcessMessage(CANMessage_t* msg)
{
    // Check firewall rules
    if (!Gateway_FilterMessage(msg->id, msg->source, msg->authenticated))
    {
        LogSecurityEvent("Blocked unauthorized message");
        return false;
    }
    
    // IDS checks
    IDS_MonitorCANBus();
    
    // Forward to destination
    return true;
}

// 4. Secure boot verifies firmware on startup
void SecureBoot(void)
{
    if (!HSM_VerifyFirmwareSignature(firmware_image, firmware_size))
    {
        // Firmware tampered - refuse to boot
        EnterSecureFailsafeMode();
    }
}
```

## 📚 References

- AUTOSAR SecOC Specification
- ISO/SAE 21434 (Cybersecurity Engineering)
- EVITA Project (E-safety Vehicle Intrusion Protected Applications)
- CAN in Automation (CiA) Security Standards

## 🎯 Study Goals

- [ ] Implement SecOC message authentication
- [ ] Understand HSM key management
- [ ] Design gateway firewall rules
- [ ] Create intrusion detection algorithm
- [ ] Apply defense-in-depth principles
- [ ] Integrate security mechanisms in AUTOSAR
