# 6.1 Cybersecurity Standards

Automotive cybersecurity is critical to protect vehicles from cyber attacks. This section covers key standards and threat analysis methodologies.

## 📋 Contents

### 1. ISO/SAE 21434 (Cybersecurity Engineering)

**ISO/SAE 21434** is the international standard for cybersecurity engineering in road vehicles.

#### Scope
- Applies to electrical/electronic systems in road vehicles
- Covers entire product lifecycle (concept → decommissioning)
- Mandatory for OEMs and suppliers
- Complements ISO 26262 (functional safety)

#### Lifecycle Phases
1. **Concept Phase**: Define cybersecurity goals
2. **Product Development**: Design with security
3. **Production**: Secure manufacturing
4. **Operations and Maintenance**: Incident response, updates
5. **End of Cybersecurity Support**: Decommissioning

#### Key Requirements
- **Cybersecurity Management System**
- **Risk Assessment**: TARA (see below)
- **Security by Design**: Secure architecture
- **Verification and Validation**
- **Incident Response**: CSMS (Cybersecurity Management System)

### 2. UNECE WP.29 (R155/R156)

**UNECE WP.29** regulations are mandatory for vehicle type approval in Europe, Japan, Korea, and other countries.

#### R155: Cybersecurity
- Requires Cybersecurity Management System (CSMS)
- Vehicle type approval must demonstrate cybersecurity measures
- Covers:
  - Threat mitigation
  - Security testing
  - Software updates security
  - Vehicle data protection
- Mandatory since July 2024 for new vehicle types

#### R156: Software Update Management System (SUMS)
- Regulates OTA software updates
- Ensures updates don't compromise safety or security
- Requires:
  - Secure update process
  - Update verification
  - Rollback capability
  - User notification

### 3. TARA (Threat Analysis and Risk Assessment)

**TARA** identifies potential cybersecurity threats and assesses risks.

#### TARA Process

**1. Asset Identification**
- Identify assets to protect (ECUs, data, communication channels)
- Example assets:
  - Engine ECU
  - Brake ECU
  - Personal data (location, contacts)
  - CAN bus
  - OTA update system

**2. Threat Scenarios**
- Identify potential attack vectors
- Example threats:
  - CAN bus injection
  - Key fob relay attack
  - OTA man-in-the-middle attack
  - Physical tampering with ECU

**3. Impact Rating**
- **Safety**: Could lead to injury/death
- **Financial**: Monetary loss
- **Operational**: Vehicle functionality loss
- **Privacy**: Personal data exposure

Impact levels: Severe, Major, Moderate, Negligible

**4. Attack Feasibility**
- **Elapsed Time**: How long to execute attack
- **Specialist Expertise**: Required skill level
- **Knowledge of Item**: Understanding needed
- **Window of Opportunity**: Access duration needed
- **Equipment**: Tools required

Feasibility levels: Very High, High, Medium, Low

**5. Risk Determination**
```
Risk = Impact × Feasibility
```

**6. Risk Treatment**
- **Avoid**: Redesign to eliminate risk
- **Reduce**: Implement countermeasures
- **Share**: Insurance, liability agreements
- **Retain**: Accept risk (if low enough)

#### Example TARA Table

| Asset | Threat | Attack Path | Impact | Feasibility | Risk | Mitigation |
|-------|--------|-------------|--------|-------------|------|------------|
| Brake ECU | Malicious CAN message | OBD-II port → CAN | Severe | Medium | High | SecOC, Gateway firewall |
| Key Fob | Relay attack | Amplify RF signal | Major | High | High | Motion detection, UWB |
| OTA System | Malicious update | Compromise backend | Severe | Low | Medium | UPTANE, Secure boot |

### 4. Security by Design

**Security by Design** integrates security throughout the development process.

#### Principles
- **Least Privilege**: Minimal access rights
- **Defense in Depth**: Multiple layers of security
- **Fail Secure**: Safe state on security failure
- **Secure by Default**: Secure initial configuration
- **Privacy by Design**: Protect personal data

#### Security Requirements Examples
```
SR-01: All ECU-to-ECU messages shall be authenticated
SR-02: Software updates shall be cryptographically signed
SR-03: Diagnostic access shall require authentication
SR-04: Personal data shall be encrypted at rest
SR-05: Security keys shall be stored in HSM
```

## 🔑 Key Concepts

- **ISO/SAE 21434**: Automotive cybersecurity engineering standard
- **UNECE WP.29 R155**: Cybersecurity type approval regulation
- **UNECE WP.29 R156**: Software update management regulation
- **TARA**: Threat Analysis and Risk Assessment
- **Security by Design**: Integrate security from the start
- **CSMS**: Cybersecurity Management System

## 💡 Practical Example

```c
/* TARA Risk Calculation Example */
typedef enum {
    IMPACT_SEVERE = 4,
    IMPACT_MAJOR = 3,
    IMPACT_MODERATE = 2,
    IMPACT_NEGLIGIBLE = 1
} Impact_t;

typedef enum {
    FEASIBILITY_VERY_HIGH = 4,
    FEASIBILITY_HIGH = 3,
    FEASIBILITY_MEDIUM = 2,
    FEASIBILITY_LOW = 1
} Feasibility_t;

typedef enum {
    RISK_VERY_HIGH,  // Impact Severe + Feasibility High/Very High
    RISK_HIGH,       // Impact Major + Feasibility High
    RISK_MEDIUM,
    RISK_LOW
} Risk_t;

Risk_t CalculateRisk(Impact_t impact, Feasibility_t feasibility)
{
    int risk_score = impact * feasibility;
    
    if (risk_score >= 12)
        return RISK_VERY_HIGH;
    else if (risk_score >= 8)
        return RISK_HIGH;
    else if (risk_score >= 4)
        return RISK_MEDIUM;
    else
        return RISK_LOW;
}

/* Example TARA for CAN Bus Attack */
void TARA_Example_CANBusAttack(void)
{
    // Asset: Brake ECU
    // Threat: Malicious CAN message to activate brakes
    // Attack Path: OBD-II port → CAN bus
    
    Impact_t impact = IMPACT_SEVERE;  // Unintended braking = severe
    
    // Feasibility assessment:
    // - Elapsed Time: < 1 day (High)
    // - Expertise: Proficient (Medium)
    // - Equipment: OBD-II adapter ($50) (High)
    Feasibility_t feasibility = FEASIBILITY_HIGH;
    
    Risk_t risk = CalculateRisk(impact, feasibility);
    // Result: RISK_VERY_HIGH
    
    // Mitigation:
    // - Implement SecOC on brake CAN messages
    // - Add gateway firewall to filter OBD-II messages
    // - Restrict OBD-II access to authenticated tools only
}
```

## 📚 References

- ISO/SAE 21434:2021 (Road vehicles - Cybersecurity engineering)
- UNECE WP.29 R155 (Cybersecurity)
- UNECE WP.29 R156 (Software Update Management System)
- SAE J3061 (Cybersecurity Guidebook for Cyber-Physical Vehicle Systems)
- NIST Cybersecurity Framework

## 🎯 Study Goals

- [ ] Understand ISO/SAE 21434 lifecycle and requirements
- [ ] Perform TARA for automotive system
- [ ] Calculate risk levels based on impact and feasibility
- [ ] Design security requirements for ECU
- [ ] Understand CSMS requirements
- [ ] Learn incident response procedures
