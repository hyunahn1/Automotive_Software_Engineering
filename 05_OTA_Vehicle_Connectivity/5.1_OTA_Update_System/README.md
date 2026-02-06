# 5.1 OTA Update System

Over-The-Air (OTA) updates enable remote software/firmware updates for vehicles, similar to smartphone updates. This is critical for Software-Defined Vehicles (SDVs).

## 📋 Contents

### 1. UPTANE Framework

**UPTANE** is a security framework specifically designed for automotive OTA updates.

#### Architecture
- **Time Server**: Provides secure time references
- **Director Repository**: Vehicle-specific metadata, update orchestration
- **Image Repository**: Software images and metadata
- **Primary ECU**: Central gateway, coordinates updates
- **Secondary ECUs**: Receive updates via primary

#### Security Mechanisms
- **Signed metadata**: Prevent unauthorized updates
- **Snapshot metadata**: Ensure consistency
- **Timestamp metadata**: Prevent replay attacks
- **Delegation**: Distribute trust across multiple keys

### 2. FOTA vs SOTA

#### FOTA (Firmware OTA)
- Low-level firmware updates (bootloader, OS, drivers)
- Safety-critical ECUs (engine, brakes)
- Requires extensive testing and validation
- Often requires vehicle to be stationary or in specific mode

#### SOTA (Software OTA)
- Application-level software updates (infotainment, navigation, features)
- Less critical than FOTA
- Can often be done while driving (background download)
- Faster rollout

### 3. Delta Updates & Rollback Mechanisms

#### Delta Updates
- Only transmit differences between old and new versions
- Reduce download size (20-30% of full image typical)
- Faster download and installation
- Algorithms: bsdiff, xdelta, custom binary diff

```c
/* Delta update application */
void ApplyDeltaUpdate(void)
{
    // Read old firmware
    uint8_t* old_firmware = ReadCurrentFirmware();
    
    // Download and read delta patch
    uint8_t* delta_patch = DownloadDeltaPatch();
    
    // Apply patch to generate new firmware
    uint8_t* new_firmware = ApplyPatch(old_firmware, delta_patch);
    
    // Verify new firmware
    if (VerifySignature(new_firmware) && VerifyChecksum(new_firmware))
    {
        // Write to inactive partition
        WriteToInactivePartition(new_firmware);
        
        // Set boot flag for new partition
        SetActivePartition(PARTITION_B);
        
        // Reboot
        SystemReboot();
    }
}
```

#### Rollback Mechanisms
- **A/B Partitioning**: Two firmware partitions (active/inactive)
  - Update writes to inactive partition
  - Boot from new partition
  - If failure, rollback to old partition
  
- **Watchdog-Based Rollback**
  - New firmware must "kick" watchdog within timeout
  - If no kick, watchdog resets and reverts to old firmware

- **Golden Image**
  - Factory firmware always available
  - Last resort if all updates fail

### 4. Secure Boot

**Secure boot** ensures only authenticated firmware can run on ECU.

#### Secure Boot Flow
```
Power On → ROM Bootloader (immutable, signed)
           ↓ Verify signature
         Bootloader (signed)
           ↓ Verify signature
         Application Firmware (signed)
           ↓ Execute
```

#### Key Components
- **Root of Trust**: Immutable ROM code with public key
- **Chain of Trust**: Each stage verifies next stage
- **Digital Signatures**: RSA or ECC signatures
- **Public Key Infrastructure (PKI)**

```c
/* Simplified secure boot verification */
bool VerifyFirmware(uint8_t* firmware, uint32_t length, uint8_t* signature)
{
    // Calculate hash of firmware
    uint8_t hash[32];
    SHA256(firmware, length, hash);
    
    // Verify signature with public key stored in ROM
    bool valid = RSA_Verify(hash, 32, signature, public_key);
    
    if (!valid)
    {
        // Signature verification failed
        TriggerSecurityEvent();
        return false;
    }
    
    return true;
}
```

## 🔑 Key Concepts

- **UPTANE**: Security framework for automotive OTA
- **FOTA**: Firmware OTA (low-level)
- **SOTA**: Software OTA (application-level)
- **Delta Update**: Transmit only differences
- **A/B Partitioning**: Dual partition for safe updates
- **Secure Boot**: Verify firmware authenticity before execution

## 💡 Practical Example

```c
/* OTA Update State Machine */
typedef enum {
    OTA_IDLE,
    OTA_CHECKING,
    OTA_DOWNLOADING,
    OTA_VERIFYING,
    OTA_INSTALLING,
    OTA_REBOOTING,
    OTA_SUCCESS,
    OTA_FAILED
} OTA_State_t;

void OTA_StateMachine(void)
{
    static OTA_State_t state = OTA_IDLE;
    
    switch (state)
    {
        case OTA_IDLE:
            if (CheckForUpdates())
                state = OTA_DOWNLOADING;
            break;
            
        case OTA_DOWNLOADING:
            if (DownloadUpdate())
                state = OTA_VERIFYING;
            else
                state = OTA_FAILED;
            break;
            
        case OTA_VERIFYING:
            if (VerifyUpdateSignature() && VerifyChecksum())
                state = OTA_INSTALLING;
            else
                state = OTA_FAILED;
            break;
            
        case OTA_INSTALLING:
            if (InstallUpdate())
                state = OTA_REBOOTING;
            else
                state = OTA_FAILED;
            break;
            
        case OTA_REBOOTING:
            SystemReboot();
            break;
            
        case OTA_SUCCESS:
            NotifyUpdateSuccess();
            state = OTA_IDLE;
            break;
            
        case OTA_FAILED:
            RollbackToPreviousVersion();
            NotifyUpdateFailed();
            state = OTA_IDLE;
            break;
    }
}
```

## 📚 References

- UPTANE Standard: https://uptane.github.io/
- ISO/SAE 21434 (Cybersecurity Engineering)
- UNECE WP.29 R155 (Cybersecurity and Software Updates)
- UNECE WP.29 R156 (Software Update Management System)

## 🎯 Study Goals

- [ ] Understand UPTANE architecture and security mechanisms
- [ ] Implement delta update generation and application
- [ ] Design A/B partitioning scheme
- [ ] Implement secure boot with signature verification
- [ ] Create OTA campaign management system
- [ ] Test rollback mechanisms
