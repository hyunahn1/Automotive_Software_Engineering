# CAN & CAN-FD

---

## What is CAN Communication?

### Background

In the early 1980s, the number of electronic control units (ECUs) in vehicles began to grow rapidly. As features such as engine control, power windows, air conditioning, and audio expanded, so did the wiring needed to connect them.

**Problem with the traditional approach: Point-to-Point wiring**

```
ECU A ──────── ECU B
  │
  └──────────── ECU C
  │
  └──────────── ECU D
  ...
```

- 10 ECUs → dozens of connection wires needed
- 100 ECUs → wiring harness fills the vehicle interior
- Result: increased weight, soaring production costs, unmaintainable systems

**Bosch's solution (1986)**

> "Instead of complex point-to-point connections, install a single shared communication line (Bus) that everyone uses together!"

```
ECU A ──┐
ECU B ──┤
ECU C ──┼──── CAN Bus (shared communication line)
ECU D ──┤
ECU E ──┘
```

This is **CAN (Controller Area Network)**.

---

## The Core of CAN: Broadcast

The most important keyword for understanding CAN is **"broadcast"**.

| Communication Type | Addressing | Operation |
|-------------------|------------|-----------|
| Internet (TCP/IP) | Source + Destination address | Delivered only to specified destination |
| Phone call | Caller + Callee number | 1:1 connection |
| **CAN** | **No address; only message ID exists** | **Broadcast to all; needed nodes receive** |

CAN communication has no "sender address" or "receiver address." There is only the **"content of the message (ID)"**—nodes that need it consume it, and those that do not discard it.

---

## Key Features of CAN

### 1. Bus Topology

There is no central hub or router. Instead, controllers (Nodes) are attached like **short branches (Stubs)** to a **single main bus (Main Bus)**.

```
                    CAN Bus (Main)
────────────────────────────────────────────────
    │          │          │          │
  ECU A      ECU B      ECU C      ECU D
 (Stub)     (Stub)     (Stub)     (Stub)
```

- **Advantage**: Wiring is dramatically reduced
- **Caution**: If stubs are too long, signal reflection can cause communication errors

### 2. Multi-Master

In typical communication (e.g., USB, SPI), a master must command "send" before a slave can transmit data. In CAN, all nodes have equal authority.

| Aspect | Behavior |
|--------|-----------|
| **When bus is idle** | Any node can transmit immediately |
| **When two nodes transmit simultaneously** | Collision occurs |
| **Collision resolution** | Bitwise Arbitration (priority) is applied — explained in detail later |

### 3. ID Filtering

Even with many messages on the bus, each ECU **receives only the messages it needs**.

```
Messages on the bus:
[ID:0x100 EngineSpeed] [ID:0x200 TransTemp] [ID:0x300 WheelSpeed] [ID:0x400 ...]

ECU A filter: receive only 0x100, 0x200
  → [ID:0x100] receive  [ID:0x200] receive  [ID:0x300] ignore  [ID:0x400] ignore

ECU B filter: receive only 0x300
  → [ID:0x100] ignore  [ID:0x200] ignore  [ID:0x300] receive  [ID:0x400] ignore
```

Each controller sets hardware **Mask & Filter**. If the ID is not registered, it is discarded without generating an interrupt. This prevents the CPU from wasting resources on irrelevant data.

---

## CAN Message Format and Data Frames

![CAN Frame Format](../assets/can_frame_format.png)

*Image source: [CAN Communication Protocol - MSS](https://mokpo.tistory.com/857)*

### Structure of the CAN Frame

The image above shows the CAN message frame structure from both transmitter and receiver perspectives.

#### Frame Field Summary

![CAN Frame Fields](../assets/can_frame_table.png)

#### Frame Components Detail

**1. SOF (Start of Frame)** - 1 bit
- Signal indicating the start of the frame
- Always Dominant (0) bit
- Synchronizes all nodes

**2. Arbitration Field**
- **Field containing the message ID**
- In CAN, the message ID is both a unique name and **the priority used for arbitration when two or more messages collide on the bus**
- **Identifier (ID)**: 11 bits (Standard) or 29 bits (Extended)
  - Determines message priority
  - **Lower ID value = higher priority**
- **RTR (Remote Transmission Request)**: 1 bit
  - Distinguishes Data Frame (0) from Remote Frame (1)

**3. Control Field** - 6 bits
- **Field containing bit values for message control**
- **IDE (Identifier Extension)**: Standard (0) vs Extended (1)
  - Indicates whether the frame is Standard or Extended
- **r0/r1 (Reserved bits)**: Reserved
- **DLC (Data Length Code)**: 4 bits
  - Indicates the length of message data
  - Specifies data field size (0–8 bytes)

**4. Data Field** - 0–8 bytes (0–64 bits)
- **Field containing the actual communication payload**
- **CAN messages can carry up to 8 bytes of data**
- Actual payload to be transmitted
- Length matches the value specified by DLC

**5. CRC Field (Check Field, Cyclic Redundancy Check)** - 16 bits
- **Field containing CRC value to detect data corruption**
- **CRC Sequence**: 15 bits
  - Checksum for error detection
  - Verifies integrity of transmitted data
- **CRC Delimiter**: 1 bit (Recessive)

**6. ACK Field (Acknowledgement)** - 2 bits
- **Field indicating successful reception to other nodes on the bus**
- **ACK Slot**: 1 bit
  - Transmitter sends Recessive (1)
  - Receiver overwrites with Dominant (0) on successful reception
- **ACK Delimiter**: 1 bit (Recessive)

**7. EOF (End of Frame)** - 7 bits
- Seven consecutive Recessive (1) bits
- Marks the end of the frame

**8. IFS (Inter-Frame Space)** - 3 bits
- Minimum gap between frames
- Waiting time before the next frame transmission

#### Bit Value Notation
- **Cyan (0)**: Dominant bit (logic 0)
- **Green (0/1)**: Dominant or Recessive (varies with data)
- **Yellow (1)**: Recessive bit (logic 1)

---

## CAN Data Frame Types

### 1. Standard CAN Message Format

**Format in which the message ID (identifier) is 11 bits.**

#### Characteristics
- Historically 11 bits provided a sufficient range
- As more messages were needed, Extended Frame with 29-bit message ID was introduced
- **When IDE bit is 0, the frame is Standard Frame Format**

#### Arbitration Field
- Field including **11-bit ID** and **RTR bit**
- Priority is determined through **Bitwise Arbitration** including the RTR bit
- **If frames with the same ID collide on the bus**, the **frame with RTR=Dominant (0) wins**

#### Frame Structure
```
┌───┬────────────┬─────┬─────────┬──────────┬─────┬─────┬─────┬─────┐
│SOF│    ID      │ RTR │ Control │   Data   │ CRC │ ACK │ EOF │ IFS │
│ 1 │  11 bits   │  1  │ 6 bits  │ 0-8 Byte │ 16  │  2  │  7  │  3  │
└───┴────────────┴─────┴─────────┴──────────┴─────┴─────┴─────┴─────┘
```

---

### Bitwise Arbitration

#### Meaning of the CAN Frame Format

**Controllers can exchange data only when the frame complies with the CAN protocol.** In other words, it is like **defining an agreement on how to exchange data**.

**CAN communication works with multiple controllers simultaneously transmitting and receiving feedback.** But when several controllers transmit at once, how is priority determined?

#### CSMA/CD+AMP: CAN's Medium Access Method

CAN manages bus access using **CSMA/CD+AMP**. It shares concepts and terms with Ethernet's CSMA/CD but operates differently.

**This is CAN's own design**, not borrowed from Ethernet. The same terms are used due to conceptual similarity.

| Component | Full Name | Meaning in CAN |
|-----------|-----------|-----------------|
| **CS** | Carrier Sense | Before transmission, verify that the bus is Idle |
| **MA** | Multiple Access | All nodes can access equally without master–slave relation |
| **CD** | Collision Detection | Collision detected in real time, bit by bit, when transmission overlaps |
| **AMP** | Arbitration on Message Priority | On collision, the message with the lower (higher priority) ID automatically wins |

**Ethernet CSMA/CD vs CAN CSMA/CD+AMP**:

| Aspect | Ethernet (CSMA/CD) | CAN (CSMA/CD+AMP) |
|--------|-------------------|-------------------|
| **Collision result** | Destructive: both stop; retransmit | Non-Destructive: winner continues |
| **Priority** | None (equal contention) | Lower ID = higher priority |
| **Retransmission** | Both sides retransmit | Winner needs no retransmission |
| **Latency** | Unpredictable under frequent collisions | Highest priority always has bounded delay |
| **Typical use** | Office networks, bulk data | Automotive control, factory automation |

#### Bus Idle Detection: How CS (Carrier Sense) Works

It is not merely "checking if the bus is empty" but must satisfy **precise conditions** defined in the standard.

```
CAN Bus Idle condition:
11 consecutive Recessive bits must be observed

Composition:
┌─────────────────────────────────────────────────────────┐
│  EOF      │ ACK Del  │       IFS        │   Bus Idle    │
│  7 bits   │  1 bit   │    3 bits        │   → Idle!     │
│ (Recess.) │(Recess.) │   (Recess.)      │               │
└─────────────────────────────────────────────────────────┘
              ↑ 11 consecutive Recessive = previous frame fully completed

Why 11?
- EOF(7) + ACK Delimiter(1) + IFS(3) = 11 bits
- No transmission attempt before this condition
- Safety mechanism so all nodes confirm frame end
```

**Role of IFS (Interframe Space)**:

```
State just after frame end:
[Transmitting] → [EOF 7 bits] → [ACK Del] → [IFS 3 bits] → [Bus Idle]
                                              ↑
                               No new transmission allowed in this period!
                               Time for RX buffer cleanup, error counter update

After IFS:
Bus Idle → all nodes waiting to transmit send SOF bit simultaneously
           → Arbitration begins!
```

#### Collision Resolution When Transmitting Simultaneously

**Situation**: Multiple ECUs detect bus Idle and attempt transmission at once.

**Solution**: **Bitwise Arbitration** — CAN's core mechanism.

#### Arbitration Principle

| Signal State | Electrical Level | Meaning | Priority |
|--------------|------------------|---------|----------|
| **Dominant** | LOW (0V) | Logic **0** | **High** |
| **Recessive** | HIGH (3.3V/5V) | Logic **1** | Low |

**Key point**:
- **HIGH signal = Recessive, LOW signal = Dominant**
- **Dominant overwrites Recessive** (electrically, LOW overwrites HIGH)

#### Wired-AND Physical Characteristic

**Why does Dominant (0) overwrite Recessive (1)?**

The CAN bus has a **Wired-AND** logical structure. This is a central concept from CAN's electrical behavior.

**Electrical operation**:

```
Recessive state (default):
- CAN_H ≈ 2.5V
- CAN_L ≈ 2.5V
- Differential (CAN_H - CAN_L) ≈ 0V
- Logically means '1'

Dominant state (active drive):
- CAN_H ≈ 3.5V  (rises)
- CAN_L ≈ 1.5V  (falls)
- Differential (CAN_H - CAN_L) ≈ 2V
- Logically means '0'
```

**Core mechanism of Wired-AND**:

| Situation | NODE A | NODE B | Bus state | Result |
|-----------|--------|--------|-----------|--------|
| Both Recessive | 1 (hold) | 1 (hold) | Recessive (1) | Bus is Recessive |
| Only A Dominant | 0 (drive) | 1 (hold) | Dominant (0) | **Dominant wins** |
| Both Dominant | 0 (drive) | 0 (drive) | Dominant (0) | Bus is Dominant |

**Why does this happen?**

1. **Recessive is "passive state"**
   - Transceiver does nothing
   - CAN_H and CAN_L held at 2.5V by termination (120Ω)
   - Follows whatever another node sends

2. **Dominant is "active state"**
   - Transceiver actively drives CAN_H HIGH and CAN_L LOW
   - **Forcibly changes** the voltage

3. **Physical law: "active drive overcomes passive hold"**
   - When one node drives the bus Dominant, all other Recessive nodes must follow
   - Basic circuit principle: **lower impedance dominates higher impedance**

**Example: Three nodes transmitting**

```
Time t1: Sending Bit 5
NODE 1: Sends Recessive(1) → Transceiver OFF → bus voltage held
NODE 2: Sends Recessive(1) → Transceiver OFF → bus voltage held
NODE 3: Sends Dominant(0)  → Transceiver ON → drives CAN_H 3.5V, CAN_L 1.5V

Result: Bus state = Dominant(0)
        NODE 1, 2 read bus as 0 → "I sent 1 but bus is 0? I lose!"
```

**Why Wired-AND enables Arbitration**

- **Non-destructive collision**: Data is not lost even when multiple nodes transmit
- **Immediate priority decision**: Determined automatically by electrical behavior
- **Hardware-level arbitration**: Resolved at the physical layer without software

This is how CAN achieves **"Collision-Free Arbitration"**. Unlike Ethernet CSMA/CD, no retransmission after collision is needed, which suits real-time communication.

#### Bitwise Arbitration Process

**Step by step**:

1. **All nodes start transmission simultaneously**
   - Transmit SOF bit (Dominant) at the same time

2. **Compare Identifier bit by bit**
   - Compare from MSB (Most Significant Bit)
   - Each node compares its sent bit with the bus state in real time

3. **Nodes sending Recessive lose**
   - If it sent Recessive (1) but bus is Dominant (0) → another node has higher priority
   - Immediately stops transmission and switches to receive mode

4. **Last remaining node wins**
   - Node with the lowest ID gains the right to transmit
   - Others wait for the next opportunity

#### Example: Three Nodes Competing

**Situation**: NODE 1, NODE 2, NODE 3 attempt to transmit at the same time.

**Each node's Identifier**:

| Bit position | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|--------------|----|---|----|---|----|---|----|---|----|---|----|---|
| **NODE 1** | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | **1** | 0 | 0 |
| **NODE 2** | 0 | 0 | 0 | 1 | 1 | **1** | 0 | 0 | 0 | 0 | 1 |
| **NODE 3** | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | **0** | 1 | 1 |
| **Bus state** | 0 | 0 | 0 | 1 | 1 | **0** | 0 | 1 | **0** | 1 | 1 |

**Arbitration process (in time order)**:

```
┌─────────┬──────────────────────────────────────────────────┐
│ Bit pos │              Arbitration process                   │
├─────────┼──────────────────────────────────────────────────┤
│ 10~6    │ [O] All nodes identical (0,0,0,1,1)               │
│         │ → Continue transmission                            │
├─────────┼──────────────────────────────────────────────────┤
│ Bit 5   │ NODE 2: 1 (Recessive) [X]                          │
│         │ NODE 1, 3: 0 (Dominant) [O]                        │
│         │ → Bus: 0 (Dominant wins)                           │
│         │ → NODE 2 loses! "I sent 1 but bus is 0?"          │
│         │ → NODE 2 stops TX, switches to RX                  │
├─────────┼──────────────────────────────────────────────────┤
│ 4~3     │ [O] NODE 1, 3 identical (0,1)                     │
│         │ → Continue transmission                            │
├─────────┼──────────────────────────────────────────────────┤
│ Bit 2   │ NODE 1: 1 (Recessive) [X]                          │
│         │ NODE 3: 0 (Dominant) [O]                            │
│         │ → Bus: 0 (Dominant wins)                           │
│         │ → NODE 1 loses! "I sent 1 but bus is 0?"           │
│         │ → NODE 1 stops TX, switches to RX                   │
├─────────┼──────────────────────────────────────────────────┤
│ 1~0     │ [WIN] Only NODE 3 remains                          │
│         │ → NODE 3 acquires TX right! Continues remaining    │
└─────────┴──────────────────────────────────────────────────┘
```

**Final priority (by ID value)**:
```
NODE 3 (ID: 00011001011₂ = 203₁₀)  ← [1st] Highest priority (TX complete)
  ↓
NODE 1 (ID: 00011001100₂ = 204₁₀)  ← [2nd] (waiting retransmission)
  ↓
NODE 2 (ID: 00011100001₂ = 225₁₀)  ← [3rd] (waiting retransmission)
```

#### RTR Bit Also Participates in Arbitration

After ID bit comparison, the **RTR (Remote Transmission Request) bit** is also part of arbitration.

```
Arbitration order:
1st: Identifier (11-bit or 29-bit)  ← Priority by ID
2nd: RTR bit                        ← Same ID → RTR decides

RTR values:
- RTR = 0 (Dominant): Data Frame     → Higher priority
- RTR = 1 (Recessive): Remote Frame  → Lower priority
```

**Why is Data Frame higher priority than Remote Frame?**

```
Example: Two nodes transmit with same ID (0x100)

Node A: Data Frame   (RTR = 0, Dominant)   → Actual data transfer
Node B: Remote Frame (RTR = 1, Recessive)  → Data request

All 11 ID bits identical: 0 0 0 0 0 0 1 0 0 0 0
RTR bit:
  Node A = 0 (Dominant)  → Wins on bus
  Node B = 1 (Recessive) → Loses

Result:
- Node A's Data Frame is transmitted
- Node B receives the data it requested as a receiver!

Logic:
"I wanted to request data, but someone is already sending it?
 I'll just receive it!" → Efficient design
```

#### Handling Losers After Arbitration

**What losers do**:

1. **Immediately switch to receive mode (key)**

```
Important:
Losing nodes were already observing the bus during arbitration.
If they switch to RX right away,
they can receive the winner's remaining frame.

Example:
NODE 2 loses at Bit 5 → switches to RX
NODE 3 keeps sending Data Field, CRC, ACK
NODE 2 receives them normally!

Implication:
- No data loss even when losing (Non-Destructive)
- Loser may still receive the data it wanted
- Winner completes broadcast to all nodes in a single TX
```

2. **Wait for retransmission**
   - When current TX ends and bus Idle (11 Recessive) is detected, try again
   - Same arbitration process repeats

3. **No loss guarantee**
   - No data loss from collision
   - All messages are eventually transmitted (in priority order)

#### Deterministic Latency

One of the most important properties of CSMA/CD+AMP.

```
Ethernet (CSMA/CD):
- Collision → random backoff → retransmit
- More collisions → unpredictable delay
- "Worst case, no idea when TX completes"
- → Unsuitable for automotive safety!

CAN (CSMA/CD+AMP):
- Highest priority message (lowest ID)
  Bus Idle → Win arbitration → TX completes immediately
- Latency = IFS time (fixed) + own frame TX time (fixed)
- Always the same → "Deterministic"

Example (500 kbps):
- IFS: 3 bits = 6 μs
- Standard Frame (8 bytes): ~130 μs
- Highest priority max latency: 6 + 130 = 136 μs (constant)
```

**Implication for automotive safety**:

```
Priority design example:
ID 0x001 : Airbag deployment          ← Highest priority (lowest ID)
ID 0x010 : Brake control
ID 0x020 : ABS control
ID 0x100 : Engine RPM
...
ID 0x700 : A/C temperature             ← Low priority

ISO 26262 (Functional Safety) requirements:
- ASIL D systems (airbag, brake) need worst-case response guarantee
- CAN's deterministic latency helps meet this
- Ethernet cannot provide the same guarantee (needs separate QoS)
```

#### Advantages of Arbitration

| Advantage | Description |
|-----------|-------------|
| **Deterministic** | Priority is clearly defined (lower ID = higher priority) |
| **Lossless** | No data loss even on collision (retransmission guaranteed) |
| **Real-time** | High-priority messages transmitted without delay |
| **Efficient** | TX possible as soon as bus is idle (no polling) |
| **Scalable** | Arbitration works the same with more nodes |
| **Non-Destructive** | Winner finishes in one TX; losers can still receive |

### 2. Extended CAN Message Format

**Unlike Standard Frame's 11-bit ID, which was sufficient at first, more IDs were needed later.** Extended Frame uses **29-bit ID** for a larger range.

#### Characteristics
- **IDE bit = 1 means Extended Frame Format**
- 11-bit Base ID + 18-bit Extended ID = **29-bit total identifier**

#### Additional fields
- **SRR (Substitute Remote Request)**: Replaces RTR in Standard Frame
- **IDE (Identifier Extension Bit)**: Indicates Extended ID (set to 1)

#### Frame structure
```
┌───┬─────────┬─────┬─────┬──────────────┬─────┬─────────┬──────────┬─────┬─────┬─────┬─────┐
│SOF│Base ID  │ SRR │ IDE │Extended ID   │ RTR │ Control │   Data   │ CRC │ ACK │ EOF │ IFS │
│ 1 │ 11 bits │  1  │  1  │   18 bits    │  1  │ 6 bits  │ 0-8 Byte │ 16  │  2  │  7  │  3  │
└───┴─────────┴─────┴─────┴──────────────┴─────┴─────────┴──────────┴─────┴─────┴─────┴─────┘
```

### 3. Remote CAN Message Format

**Remote Frame has no data field.**

#### Purpose
- Sent when **a message was not received correctly and retransmission is needed**
- **Notifies another node to send data**
- Used in **aviation and marine** where all data must be received correctly

#### Characteristics
- **RTR bit set to 'r' (Recessive, 1)** to indicate data request
- **No Data Field** (DLC indicates requested data length)

#### Frame structure
```
┌───┬────────────┬─────┬─────────┬─────┬─────┬─────┬─────┐
│SOF│    ID      │ RTR │ Control │ CRC │ ACK │ EOF │ IFS │
│ 1 │  11 bits   │ 1(r)│ 6 bits  │ 16  │  2  │  7  │  3  │
└───┴────────────┴─────┴─────────┴─────┴─────┴─────┴─────┘
                           (No Data Field)
```

### 4. Error CAN Message Format

**Transmitted when an error defined in CAN is detected.**

#### Error Flag Types

| Error Flag | Description | Composition |
|------------|-------------|-------------|
| **Active Error Flag** | Sent by Error Active node | 6 consecutive Dominant bits |
| **Passive Error Flag** | Sent by Error Passive node | 6 consecutive Recessive bits |

#### Error Frame Structure
```
┌──────────────────┬───────────────────┐
│   Error Flag     │ Error Delimiter   │
│   (6 bits)       │   (8 bits)        │
│  Dominant or     │  8 Recessive bits │
│  Recessive       │                   │
└──────────────────┴───────────────────┘
```

#### Superposition
- **Triggered when other nodes detect Bit Stuffing error in the Error Frame**
- Multiple nodes detecting errors → Error Flags overlap → 6+ consecutive Dominant bits possible

#### Error Delimiter
- **8 consecutive Recessive bits**
- Marks the end of the Error Frame

#### Error State Management

| State | Condition | Behavior |
|-------|-----------|----------|
| **Error Active** | TEC < 128, REC < 128 | Can send Active Error Flag |
| **Error Passive** | TEC ≥ 128 or REC ≥ 128 | Can only send Passive Error Flag |
| **Bus-Off** | TEC > 255 | Completely blocked from bus |

*TEC: Transmit Error Counter, REC: Receive Error Counter*

## CAN Bus Topology

![CAN Bus Topology](../assets/can_bus_topology.png)

### Physical Network Structure

The diagram above shows the physical topology of the CAN bus.

#### Main components
- **Linear Bus Topology**: All nodes are on one bus line
- **Termination Resistors (120Ω)**:
  - **Required at both ends** of the bus
  - Suppress signal reflection and improve link quality
  - Two 120Ω resistors in parallel form 60Ω impedance

#### Network characteristics
- **Multi-drop connection**: Multiple ECUs/nodes in parallel on one bus
- **Two-wire differential**: CAN_H (High) and CAN_L (Low)
- **Bus length**: Max 40 m @ 1 Mbps (varies with speed)
- **Number of nodes**: Up to 2032 in theory; ~30–64 in practice

#### Automotive application
- Each ECU connects to the main bus via short stubs
- Flight Computer / Gateway acts as central hub
- Minimizes wiring for weight and cost reduction

---

### CAN Transceiver Architecture

![CAN Transceiver](../assets/can_transceiver.png)

#### Role Division: "Thinker" vs "Speaker"

CAN architecture separates the **"thinker" (MCU)** from the **"speaker" (Transceiver)**.

##### MCU (Microcontroller Unit) – "Thinker"

| Item | Description |
|------|-------------|
| **Role** | Generates payload, manages protocol (ID, CRC, etc.) |
| **Interface** | Digital logic (TTL/CMOS) |
| **Pins** | CAN_TX (transmit), CAN_RX (receive) |
| **Voltage** | 0 V or 3.3 V / 5 V (depends on MCU supply) |

##### CAN Transceiver – "Speaker"

| Item | Description |
|------|-------------|
| **Role** | Converts MCU digital signal to **differential signal** for the bus; reads bus voltage and converts back to digital for the MCU |
| **Interface** | Voltage difference (differential) |
| **Pins** | CAN_H, CAN_L |
| **Voltage** | 1.5 V ~ 3.5 V (typical High Speed CAN) |

#### Signal Conversion

This clarifies how data is converted between MCU and transceiver.

##### Data via Voltage Difference

**CAN uses the voltage difference between the two lines** to convey data.

| Signal | CAN_H | CAN_L | Differential (CAN_H - CAN_L) | Meaning |
|--------|-------|-------|------------------------------|---------|
| **Recessive** | 2.5 V | 2.5 V | **0 V** | Logic **1** |
| **Dominant** | 3.5 V | 1.5 V | **2 V** | Logic **0** |

**Key point**: CAN_H uses 2.5 V–3.5 V; CAN_L uses 2.5 V–1.5 V. **No difference** = Recessive; **difference present** = Dominant.

##### MCU → CAN Bus (TX)

| MCU (TX) | FET state | CAN_H | CAN_L | Bus state | Logic |
|----------|-----------|-------|-------|-----------|-------|
| **HIGH** | Inactive | 2.5 V (pull-up) | 2.5 V (pull-up) | **Recessive** | **1** |
| **LOW** | Active | 5 V (or 3.5 V) | GND (or 1.5 V) | **Dominant** | **0** |

**Operation**:
1. **MCU TX HIGH**
   - FET **off**
   - 2.5 V pull-up on both CAN_H and CAN_L
   - No difference → **Recessive (1)**

2. **MCU TX LOW**
   - FET **on**
   - CAN_H at 5 V (or 3.5 V), CAN_L at GND (or 1.5 V)
   - Difference present → **Dominant (0)**

##### CAN Bus → MCU (RX)

**The transceiver decides Recessive vs Dominant from the CAN_H and CAN_L voltages.**

| Bus state | CAN_H - CAN_L | Transceiver | RX to MCU | Logic |
|-----------|---------------|-------------|-----------|-------|
| **Recessive** | 0 V | Recessive | **HIGH** | **1** |
| **Dominant** | ~2 V | Dominant | **LOW** | **0** |

**Operation**:
- **Transceiver RX**:
  - Recessive → **HIGH** to MCU
  - Dominant → **LOW** to MCU

##### Signal Conversion Summary

| MCU logic | Pin (TX) | Transceiver | Bus state | Differential |
|-----------|----------|-------------|-----------|--------------|
| **Logic 0 (Dominant)** | 0 V (Low) | FET on → voltage diff | CAN_H: 3.5 V / CAN_L: 1.5 V | **2 V** |
| **Logic 1 (Recessive)** | 3.3 V / 5 V (High) | FET off → pull-up | CAN_H: 2.5 V / CAN_L: 2.5 V | **0 V** |

**Note**: MCU CAN_TX **0 V (Low)** corresponds to bus **Dominant (0)**. (Similar to active-low.)

#### Components

**1. Controller (MCU)**
- Microcontroller that handles the CAN protocol
- **TX (Transmit)**: Sends TX signal to transceiver
- **RX (Receive)**: Receives RX signal from transceiver

**2. CAN Transceiver**
- **Physical layer conversion**
- Converts MCU digital signal to differential
- Composed of two differential amplifiers
  - **TX amplifier**: TX → CAN_H and CAN_L
  - **RX amplifier**: CAN_H, CAN_L differential → RX

**3. CAN Bus (CAN_H, CAN_L)**
- **Differential pair**
- Provides noise-resistant communication

#### Benefits of Differential Signaling

| Benefit | Description |
|---------|-------------|
| **Noise immunity** | External noise affects CAN_H and CAN_L equally → cancels in differential |
| **EMI reduction** | Twisted pair reduces EMI |
| **Long distance** | Robust to attenuation; up to 40 m |
| **Reliability** | Stable in harsh automotive electrical environment |

#### Representative CAN Transceiver ICs

| Vendor | Model | Notes |
|--------|-------|-------|
| **Texas Instruments** | SN65HVD230 | 3.3 V, low power |
| **NXP** | TJA1050 | 5 V, industry standard |
| **Microchip** | MCP2551 | 5 V, high reliability |
| **Infineon** | TLE9251VSJ | Automotive, AEC-Q100 |

#### Typical Connection

```
┌─────────────┐
│  MCU/ECU    │
│             │
│   CAN TX ───┼──→ Transceiver TX ──→ CAN_H ───┐
│             │                                 │  CAN Bus
│   CAN RX ←──┼──← Transceiver RX ←── CAN_L ←──┤  (Twisted Pair)
│             │                                 │
└─────────────┘                                 │
                                                │
        120Ω Termination Resistor               │
                ↓                               │
        CAN_H ─────────────────────────────── Other Nodes
        CAN_L ─────────────────────────────────┘
```

---

### Why Use a Separate Transceiver?

Integrating the transceiver into the MCU would be convenient, but it is kept separate for the following reasons.

#### 1. Voltage Level Mismatch

**Issue**
- MCU usually operates at **3.3 V or 5 V**
- CAN bus is exposed to **high voltage** from shorts, noise, etc.

**Solution**
- Transceiver provides level translation
- MCU stays in the safe low-voltage range

#### 2. Protection

**MCU protection**
- If **ESD or surge** occurs, the **transceiver absorbs damage**
- Acts as a **buffer** to protect the expensive MCU

#### 3. Design Flexibility

| Aspect | Description |
|--------|-------------|
| **Easy replacement** | Swap transceiver for different CAN types (Low Speed, High Speed, CAN-FD) |
| **Debugging** | Easier to isolate transceiver vs MCU failures |
| **Standardization** | Same MCU, different transceivers for various platforms |

#### 4. Electrical Optimization

**Transceiver-specific features**
- **Differential signaling**: Precise timing and voltage control
- **Bus collision detection**: Detects simultaneous transmit
- **Slew control**: Rise/fall time control for EMI
- **Short/open detection**: Monitors bus faults

---

## CAN Error Handling

### Error Detection Mechanisms

**When an error occurs, an Error Frame is transmitted.** On Error Frame, TX failure is recognized and the node waits for a retransmission opportunity.

#### CAN Error Types

| Error type | Description | Cause |
|------------|-------------|-------|
| **BIT error** | TX bit ≠ RX bit | Bus collision, noise |
| **ACK error** | No receiver ACK | Disconnect, bad contact |
| **FORMAT error** | Dominant (0) in CRC Del, ACK Del, or EOF | Frame format violation |
| **STUFF error** | Bit Stuffing rule violated | 5 identical bits, no opposite bit |
| **CRC error** | CRC mismatch | Data corruption, bit flips |

#### Bit Stuffing Rule

CAN inserts a **reversal bit** after every **5 consecutive identical bits**.

**Purpose**:
- Maintain synchronization (avoid loss of sync on long runs)
- Detect Bit Stuffing errors

**Example**:
```
Original:      1 1 1 1 1 0 0 0 0 0 1
               └─────┘       └─────┘
                5 same        5 same
                   ↓             ↓
After stuffing:  1 1 1 1 1 [0] 0 0 0 0 0 [1] 1
                            ↑           ↑
                         Inserted    Inserted
```

### Error Counter

Each CAN controller has **TEC (Transmit Error Counter)** and **REC (Receive Error Counter)**.

#### Counter Rules

| Event | TEC change | REC change |
|-------|------------|------------|
| **TX error** | +8 | - |
| **RX error** | - | +1 |
| **Successful TX** | -1 | -1 |
| **Successful RX** | - | -1 (conditional) |

**Why +8 for TX error?**
- TX errors are treated more severely (bad TX disrupts whole network)
- Quickly moves toward Bus-Off to isolate faulty node

### Error States

![CAN Error States](../assets/can_error_states.png)

*Image source: [CAN Communication Overview - Mechatronics](https://m.blog.naver.com/lagrange0115/221941482740)*

CAN nodes have three states depending on error counter values.

#### 1. Error Active (Normal)

**Condition**:
- TEC ≤ 127 **AND** REC ≤ 127

**Behavior**:
- Normal TX/RX
- On error: sends **Active Error Flag** (6 consecutive Dominant bits)
- Active Error Flag notifies others that an error occurred

**Characteristics**:
- Initial state
- Counter decreases by 1 on successful TX/RX
- Can recover to normal

#### 2. Error Passive (Warning)

**Condition**:
- TEC > 127 **OR** REC > 127
- TEC ≤ 255 **AND** REC ≤ 255

**Behavior**:
- TX/RX possible but restricted
- On error: sends **Passive Error Flag** (6 consecutive Recessive bits)
- Passive Error Flag does not disturb others (Recessive, overwritten by others)

**Characteristics**:
- Indicates a **faulty node**
- Extra wait after TX (Suspend Transmission: 8 bit time)
- Can return to Error Active if errors decrease

#### 3. Bus-Off (Blocked)

**Condition**:
- TEC > 255

**Behavior**:
- **Node is removed from the CAN network**
- No further TX/RX
- Does not affect the bus

**Recovery**:
- Detect **128 consecutive sequences of 11 Recessive bits** (very long)
- Or **hardware reset** (MCU restart)

**Purpose**:
- Prevents a faulty node from disrupting the bus
- Protects overall network stability

### Error State Transition Diagram

```
        ┌──────────────────────┐
        │   RESET / INIT       │
        └──────────┬───────────┘
                   ↓
        ┌──────────────────────┐
        │   Error Active       │  ← Initial state
        │  TEC ≤ 127           │
        │  REC ≤ 127           │
        └──────────┬───────────┘
                   ↓ TEC > 127 OR REC > 127
        ┌──────────────────────┐
        │  Error Passive       │
        │  TEC > 127           │
        │  REC > 127           │
        └──────────┬───────────┘
                   ↓ TEC > 255
        ┌──────────────────────┐
        │    Bus-Off           │  ← Network blocked
        │  TEC > 255           │
        └──────────────────────┘
                   ↑
                   │ 128 × 11 Recessive or
                   │ Hardware Reset
                   ↓
        ┌──────────────────────┐
        │   Error Active       │
        └──────────────────────┘
```

### Error Handling Flow

**When an error occurs**:

```
1. Error detection (BIT, ACK, FORMAT, STUFF, CRC)
         ↓
2. Error counter update
   - TX error: TEC += 8
   - RX error: REC += 1
         ↓
3. Transmit Error Frame
   - Error Active: Active Error Flag (6 Dominant)
   - Error Passive: Passive Error Flag (6 Recessive)
         ↓
4. Discard current frame
         ↓
5. Wait for retransmission
   - Error Active: retry immediately
   - Error Passive: wait 8 bit time, then retry
         ↓
6. State check
   - TEC/REC ≤ 127: remain Error Active
   - TEC/REC > 127: switch to Error Passive
   - TEC > 255: switch to Bus-Off
```

### Example: Bus-Off from Bad Contact

**Scenario**: CAN connector has poor contact.

```
Time 0ms:   TX attempt → ACK error → TEC = 8
Time 10ms:  TX attempt → ACK error → TEC = 16
Time 20ms:  TX attempt → ACK error → TEC = 24
...
Time 150ms: TX attempt → ACK error → TEC = 128 → Error Passive [Warning]
Time 160ms: TX attempt → ACK error → TEC = 136
...
Time 400ms: TX attempt → ACK error → TEC = 256 → Bus-Off [Blocked]

Result: ECU completely removed from CAN network
```

### Error Management Strategy

#### Software Response

```c
/* Error state monitoring */
void CAN_ErrorMonitoring(void)
{
    uint8_t tec = CAN_GetTEC();  // Transmit Error Counter
    uint8_t rec = CAN_GetREC();  // Receive Error Counter
    CAN_ErrorState_t state = CAN_GetErrorState();
    
    if (state == ERROR_PASSIVE)
    {
        /* Warning: communication quality degraded */
        LogWarning("CAN Error Passive: TEC=%d, REC=%d", tec, rec);
        
        /* Increase retry interval */
        SetRetryInterval(RETRY_SLOW);
    }
    else if (state == BUS_OFF)
    {
        /* Critical: network blocked */
        LogError("CAN Bus-Off: TEC=%d", tec);
        
        /* Attempt recovery */
        CAN_Reset();  // Hardware reset
        
        /* Store diagnostic code */
        SetDTC(DTC_CAN_BUS_OFF);
        
        /* Notify driver */
        DisplayWarning("CAN Communication Error");
    }
}
```

#### Hardware Response

**Prevention**:
- Reliable connectors (weather-proof, vibration-resistant)
- Shielded wiring (EMI)
- Proper termination (120Ω)
- Transceiver protection (ESD)

**Recovery**:
- Watchdog for periodic state check
- Auto-reset on Bus-Off
- Limp-home mode if it recurs

### Error Statistics and Diagnostics

**Monitoring error rate**:

```c
/* Error statistics */
typedef struct {
    uint32_t bit_error_count;
    uint32_t ack_error_count;
    uint32_t format_error_count;
    uint32_t stuff_error_count;
    uint32_t crc_error_count;
    uint32_t bus_off_events;
} CAN_ErrorStats_t;

void CAN_UpdateErrorStats(CAN_ErrorType_t error_type)
{
    switch (error_type)
    {
        case ERROR_BIT:
            error_stats.bit_error_count++;
            break;
        case ERROR_ACK:
            error_stats.ack_error_count++;
            /* ACK errors often indicate wiring issues */
            if (error_stats.ack_error_count > 10)
            {
                SetDTC(DTC_CAN_WIRING_FAULT);
            }
            break;
        case ERROR_FORMAT:
            error_stats.format_error_count++;
            break;
        case ERROR_STUFF:
            error_stats.stuff_error_count++;
            break;
        case ERROR_CRC:
            error_stats.crc_error_count++;
            /* CRC errors often indicate noise */
            break;
    }
}
```

---

## CAN Database (DBC Files)

### What is a DBC File?

The CAN frame structure, arbitration, and error handling described so far all concern **"how to transmit data"** (physical and data link layers).

DBC addresses a different question:

> **"What do those 0s and 1s on the bus mean?"**

DBC (Data Base CAN) is a text-based format created by Vector Informatik. It acts as a **decryption key** that converts CAN **raw bytes (0x00–0xFF) into human-readable physical values (rpm, km/h, degC)** and as a **Communication Specification**.

```
Raw data received from CAN bus:
ID: 0x200, Data: [0A 28 50 FF 00 00 00 00]

Without DBC:  "0x0A 0x28 0x50... what is this?"

With DBC:     EngineSpeed = 2600 rpm
              WaterTemp   = 40 degC
```

---

### 1. DBC File Structure

A DBC file is made of **sections in a fixed order** from top to bottom.

```
vehicle.dbc structure:

VERSION ""                    ← Version (often empty)

NS_ :                         ← Namespace (keyword list)
    NS_DESC_
    CM_
    BA_DEF_
    BA_
    VAL_
    ...

BS_:                          ← Bus Speed (e.g., 500 kbps)

BU_: ECU_Engine ECU_Brake ECU_Cluster ECU_ADAS   ← Node list

BO_ 512 EngineData: 8 ECU_Engine                 ← Message definition
 SG_ EngineSpeed : 0|16@1+ (0.25,0) [0|16383.75] "rpm" ECU_Cluster

CM_ SG_ 512 EngineSpeed "Engine speed";           ← Comment

BA_DEF_ BO_ "GenMsgCycleTime" INT 0 10000;        ← Attribute definition
BA_ "GenMsgCycleTime" BO_ 512 10;                 ← Attribute value

VAL_ 512 GearStatus 0 "Park" 1 "Reverse" 3 "Drive"; ← Value table
```

**Hierarchy**:

```
Network
└── Node (BU_): ECUs on the network
    └── Message (BO_): CAN frame sent by ECU (per ID)
        ├── Signal (SG_): Individual data (RPM, speed, etc.)
        └── Attributes (BA_): Metadata (period, TX type)
```

---

### 2. Message Definition: BO_

```
Format:
BO_ [MessageID] [MessageName]: [DLC] [Transmitter]

Example:
BO_ 512 EngineData: 8 ECU_Engine
 SG_ EngineSpeed : 0|16@1+ (0.25,0) [0|16383.75] "rpm" ECU_Cluster
 SG_ WaterTemp   : 16|8@1+ (1,-40)  [-40|215]    "degC" ECU_Cluster
```

| Field | Example | Description |
|-------|---------|-------------|
| `BO_` | - | Keyword (German: Botschaft = Message) |
| `MessageID` | `512` | CAN ID (decimal). **Standard ID as-is; Extended ID = value + 0x80000000** |
| `MessageName` | `EngineData` | Message name (no spaces) |
| `DLC` | `8` | Data length (0–8 bytes) |
| `Transmitter` | `ECU_Engine` | Node that sends this message |

**Extended CAN ID notation**:

```
Standard ID (11 bit):
BO_ 512 EngineData: 8 ECU_Engine
    ↑ 512 = 0x200 (as written)

Extended ID (29 bit):
BO_ 2147484160 EngineDataExt: 8 ECU_Engine
    ↑ 2147484160 = 0x80000200 = 0x80000000 + 0x200

Rule:
Extended ID = Actual CAN ID + 0x80000000 (2147483648)

Parsing:
if msg_id & 0x80000000:
    can_id = msg_id & 0x1FFFFFFF   # Extract 29-bit ID
    is_extended = True
else:
    can_id = msg_id                # 11-bit ID as-is
    is_extended = False
```

---

### 3. Signal Definition: SG_

Defines how the 8-byte (64-bit) space is divided.

```
Format:
SG_ [SignalName] : [StartBit]|[Length]@[ByteOrder][Signedness] ([Factor],[Offset]) [Min|Max] "[Unit]" [Receiver]

Example:
SG_ EngineSpeed : 0|16@1+ (0.25,0) [0|16383.75] "rpm" ECU_Cluster
     │             │   │   │ │      │      │       │     │
     │             │   │   │ │      │      │       │     └── Receiver
     │             │   │   │ │      │      │       └── Unit
     │             │   │   │ │      │      └── Valid range
     │             │   │   │ │      └── (Factor, Offset)
     │             │   │   │ └── Signedness (+/-)
     │             │   │   └── Byte Order (@1/@0)
     │             │   └── Bit length
     │             └── Start bit
     └── Signal name
```

#### ① StartBit

**Intel and Motorola use different bit numbering.** This is the most confusing part.

```
8-byte frame bit numbering:

         Byte 0          Byte 1          Byte 2       ...
Intel:  [7][6][5][4][3][2][1][0] [15][14][13][12][11][10][9][8] [23]...
         ↑ MSB direction                ↑ LSB=0, then increment

Motorola:[7][6][5][4][3][2][1][0] [15][14][13][12][11][10][9][8] [23]...
          ↑ Same numbering

Difference in StartBit meaning:
- Intel   (@1): StartBit = LSB position
- Motorola(@0): StartBit = MSB position
```

**Intel (Little Endian, @1)**:

```
SG_ EngineSpeed : 0|16@1+   ← StartBit=0 (LSB), 16 bits

         Byte 0                    Byte 1
  [ 7][ 6][ 5][ 4][ 3][ 2][ 1][ 0] [15][14][13][12][11][10][ 9][ 8]
                                  ↑                               ↑
                                LSB(bit0)                      MSB(bit15)

Memory order: Byte0 = low byte, Byte1 = high byte
RX data: [0x28][0x0A] → Little Endian → 0x0A28 = 2600
```

**Motorola (Big Endian, @0)**:

```
SG_ EngineSpeed : 7|16@0+   ← StartBit=7 (MSB), 16 bits

         Byte 0                    Byte 1
  [ 7][ 6][ 5][ 4][ 3][ 2][ 1][ 0] [15][14][13][12][11][10][ 9][ 8]
    ↑                                                           ↑
  MSB(bit7)                                                  LSB(bit8)

Memory order: Byte0 = high byte, Byte1 = low byte
RX data: [0x0A][0x28] → Big Endian → 0x0A28 = 2600
```

**Practical note**:

| Format | Notation | Common use | Parsing |
|--------|----------|------------|---------|
| Intel | `@1` | ARM MCU, PC (most) | StartBit = LSB |
| Motorola | `@0` | Traditional automotive, PowerPC | StartBit = MSB |

Same StartBit=0 can read different bytes depending on endianness. **Both can appear in one DBC file**, so check each signal.

#### ② Length

```
SG_ EngineSpeed : 0|16@1+
                     ↑ 16 bits = 2 bytes

Typical signal sizes:
- 1 bit:  Boolean (ON/OFF)
- 4 bit:  Small integer (gear: 0–15)
- 8 bit:  Temperature, pressure (0–255)
- 16 bit: RPM, speed (0–65535)
- 32 bit: Timestamp, odometer
```

#### ③ Byte Order & Signedness

```
Byte Order:
  @1 → Intel (Little Endian)
  @0 → Motorola (Big Endian)

Signedness:
  + → Unsigned (0 and positive only)
  - → Signed (2's complement, negative possible)

Combinations:
  @1+  Intel  Unsigned  (most common)
  @1-  Intel  Signed
  @0+  Motorola Unsigned
  @0-  Motorola Signed
```

#### ④ Factor & Offset (Physical Value Conversion)

```
Formula:
Physical_Value = (Raw_Value × Factor) + Offset

Example:
SG_ EngineSpeed : 0|16@1+ (0.25, 0) [0|16383.75] "rpm"
                            │      │
                          Factor  Offset

RX from CAN: 0x0064 (= 100)
Physical = 100 × 0.25 + 0 = 25.0 rpm

SG_ WaterTemp : 16|8@1+ (1, -40) [-40|215] "degC"
                          │    │
                        Factor Offset

RX from CAN: 0x50 (= 80)
Physical = 80 × 1 + (-40) = 40 degC
```

**Why Factor and Offset?**

```
Reason 1: Decimal precision
- CAN carries integers only (Raw = integer)
- Factor = 0.25 → values in 0.25 steps
- Example: Raw 100 → 25.0 rpm

Reason 2: Negative values (Offset)
- Raw is always non-negative
- Offset = -40 → physical range shifts to -40~215
- Example: Raw 0 → -40 degC

Reason 3: Resolution vs range trade-off
- 16 bit → 0~65535
- Factor = 0.1 → 0.0~6553.5 (1 decimal, narrow range)
- Factor = 1 → 0~65535 (integer, wide range)
- Choose Factor based on required resolution and range
```

#### ⑤ Min | Max (Valid Range)

```
SG_ EngineSpeed : 0|16@1+ (0.25,0) [0|16383.75] "rpm"
                                     ↑      ↑
                                    Min    Max

Note:
- Min/Max are physical values (after Factor/Offset)
- Engine RPM Raw range: 0~65535
- Factor=0.25 → physical 0~16383.75 rpm
- 16383 rpm is unrealistic; document actual range separately
```

#### ⑥ Receiver

```
SG_ EngineSpeed : 0|16@1+ (0.25,0) [0|16383.75] "rpm" ECU_Cluster,ECU_ADAS

Multiple receivers: comma-separated

Vector__XXX:
- Special value in Vector tools
- "Receiver unspecified" or "any node can receive"
```

---

### 4. Value Table: VAL_

Used when the signal represents discrete **states**, not continuous values (RPM, speed). Same concept as C `enum`.

```
Format:
VAL_ [MessageID] [SignalName] [Value] "Description" [Value] "Description" ... ;

Example:
VAL_ 512 GearStatus 0 "Park" 1 "Reverse" 2 "Neutral" 3 "Drive" ;

Raw → meaning:
  0 → "Park"
  1 → "Reverse"
  2 → "Neutral"
  3 → "Drive"
```

---

### 5. Multiplexed Signals: MUX

Sends different kinds of data with one message ID, depending on a selector. Used to work around the 8-byte limit.

```
Concept:
Value of a multiplexer bit selects which signal occupies the same bits.

Syntax:
SG_ MuxSignal M   : ...    ← M: Multiplexer (mode selector)
SG_ Signal_A  m0  : ...    ← m0: valid when MuxSignal=0
SG_ Signal_B  m1  : ...    ← m1: valid when MuxSignal=1
SG_ Signal_C  m2  : ...    ← m2: valid when MuxSignal=2
```

---

### 6. Attributes: BA_DEF_ / BA_

Adds metadata to messages and signals. Most important: **Cycle Time** and **Send Type**.

```
Format:
BA_DEF_ [Target] "[AttrName]" [Type] [Range];   ← Define
BA_ "[AttrName]" [Target] [ID] [Value];          ← Set value

Example:
BA_ "GenMsgCycleTime" BO_ 512 10;         ← 10 ms period
BA_ "GenMsgSendType"  BO_ 512 "Cyclic";
BA_ "GenMsgCycleTime" BO_ 768 0;          ← Event (no period)
BA_ "GenMsgSendType"  BO_ 768 "Event";
```

**Send Type**:

| Send Type | Description | Example |
|-----------|-------------|---------|
| `Cyclic` | Periodic | Engine RPM (10 ms), vehicle speed (20 ms) |
| `Event` | On change only | Door open/close, button |
| `CyclicEvent` | Periodic + on change | Gear status |
| `NoMsgSendType` | Undefined | RX-only messages |

---

### 7. Comments: CM_

```
Format:
CM_ BO_ [MessageID] "[Comment]";
CM_ SG_ [MessageID] [SignalName] "[Comment]";
```

---

### 8. Complete DBC Example

**DBC file (vehicle.dbc)**:

```
VERSION ""
NS_ :
BS_: 500
BU_: ECU_Engine ECU_Brake ECU_Cluster ECU_ADAS

BO_ 512 EngineData: 8 ECU_Engine
 SG_ EngineSpeed : 0|16@1+  (0.25,0)  [0|16383.75] "rpm"  ECU_Cluster,ECU_ADAS
 SG_ WaterTemp   : 16|8@1+  (1,-40)   [-40|215]    "degC" ECU_Cluster
 SG_ ThrottlePos : 24|8@1+  (0.4,0)   [0|100]      "%"    ECU_ADAS
 SG_ GearStatus  : 32|4@1+  (1,0)     [0|15]       ""     ECU_Cluster

VAL_ 512 GearStatus 0 "Park" 1 "Reverse" 2 "Neutral" 3 "Drive" 15 "Invalid";
BA_ "GenMsgCycleTime" BO_ 512 10;
BA_ "GenMsgSendType"  BO_ 512 "Cyclic";
```

**Decoding received data**:

```
RX: ID 0x200 (512), Data: [28 0A 50 03 00 00 00 00]

EngineSpeed (0|16@1+): 0x0A28 = 2600 → 650.0 rpm
WaterTemp   (16|8@1+): 0x50 = 80   → 40.0 degC
ThrottlePos (24|8@1+): 0x03 = 3    → 1.2 %
GearStatus  (32|4@1+): 0            → "Park"
```

---

### 9. Python cantools

```python
# pip install cantools
import cantools

db = cantools.database.load_file('vehicle.dbc')
msg = db.get_message_by_name('EngineData')

# Decode
raw = bytes([0x28, 0x0A, 0x50, 0x03, 0x00, 0x00, 0x00, 0x00])
decoded = db.decode_message(512, raw)
# {'EngineSpeed': 650.0, 'WaterTemp': 40.0, ...}

# Encode
encoded = msg.encode({'EngineSpeed': 3000.0, 'WaterTemp': 90.0, ...})
```

---

### 10. DBC Tools

| Tool | Vendor | Purpose |
|------|--------|---------|
| **CANdb++** | Vector | DBC create/edit IDE |
| **CANoe** | Vector | DBC-based simulation/test |
| **PCAN-View** | Peak System | Free CAN monitor, DBC support |
| **cantools** | Python | DBC parse, encode/decode |
| **SavvyCAN** | - | Open-source CAN analyzer |

---

## CAN Bit Timing

### What is Bit Timing?

In CAN, one bit is not merely High/Low. It is divided into **4 segments**, whose sum is the **Nominal Bit Time**.

The minimum time unit is **Tq (Time Quantum)**. Each segment is composed of multiple Tq.

```
Nominal Bit Time = Sync_Seg + Prop_Seg + Phase_Seg1 + Phase_Seg2
```

**Why it matters**:
- Bad Bit Timing → communication fails when cable length increases
- Errors at certain temperatures (clock drift)
- Failure with specific nodes (Oscillator tolerance violation)

### 1. Time Quantum (Tq)

**Formula**: `Tq = Prescaler / f_clk`

**Example**: f_clk = 80 MHz, Prescaler = 4 → Tq = 50 ns

### 2. Four Segments

```
1 Bit Time:
┌──────────┬────────────────┬───────────────┬───────────────┐
│ Sync_Seg │   Prop_Seg     │  Phase_Seg1   │  Phase_Seg2   │
│  1 Tq    │  1 ~ 8 Tq     │  1 ~ 8 Tq    │  ~ Tq        │
└──────────┴────────────────┴───────────────┴───────────────┘
                                            ↑
                                       Sample Point
```

| Segment | Length | Role |
|---------|--------|------|
| **Sync_Seg** | Fixed 1 Tq | Bit start, sync edge |
| **Prop_Seg** | 1~8 Tq | Propagation delay compensation |
| **Phase_Seg1** | 1~8 Tq | Buffer before Sample Point |
| **Phase_Seg2** | ≥ Phase_Seg1, IPT | Buffer after Sample Point |

**Sample Point** = boundary between Phase_Seg1 and Phase_Seg2. Typical target: **87.5%** of bit time.

**SJW (Synchronization Jump Width)**: Max Tq adjustment for resynchronization (1~4 Tq).

---

## CAN-FD (CAN with Flexible Data-rate)

### A. Overview

**Limitations of Classic CAN**:
- Max 8 bytes per frame
- ~500 kbps typical
- Insufficient for ADAS, OTA, camera data

**CAN-FD (Bosch, 2012)**:
1. **Flexible Data-rate**: Slow arbitration, fast data phase
2. **Payload up to 64 bytes**

### B. Key Bits

| Bit | Name | Role |
|-----|------|------|
| **FDF** | Flexible Data-rate Format | FDF=1 → CAN-FD frame |
| **BRS** | Bit Rate Switch | BRS=1 → switch to Data Phase speed |
| **ESI** | Error State Indicator | 1 = node in Error Passive |

### C. Two-Stage Bitrate

```
┌─────────────────────────────────────────────────────────────┐
│ Arbitration Phase (500 kbps)  │  Data Phase (2~8 Mbps)       │
│ SOF, ID, FDF, BRS, DLC       │  Data, CRC                  │
└─────────────────────────────────────────────────────────────┘
```

**DLC mapping (CAN-FD)**: DLC 9~15 → 12, 16, 20, 24, 32, 48, 64 bytes

### D. Frame Structure

```
CAN-FD Frame:
┌───┬────────┬───┬───┬───┬───┬────┬─────────────────────┬─────────┬───┬─────┬───┐
│SOF│ID(11b) │r1 │FDF│res│BRS│ESI │DLC │   Data (0-64B)  │  CRC   │ACK│ EOF │IFS│
└───┴────────┴───┴───┴───┴───┴────┴─────────────────────┴─────────┴───┴─────┴───┘
  ↑ Slow (500k) ↑       ↑ Speed switch here              ↑         ↑ Slow again
```

### E. Use Cases

| Use Case | Classic CAN | CAN-FD |
|----------|-------------|--------|
| **OTA firmware** | 30+ min (7B chunks) | 2~3 min (62B chunks) |
| **Camera metadata** | 6 frames, 1.3 ms | 1 frame, 280 μs |
| **XCP calibration** | Slow map transfer | 12× faster |

### F. Hardware

- **Controller**: M_CAN (CAN-FD capable)
- **Transceiver**: CAN-FD transceiver (high slew rate)

---

## CAN Security Vulnerabilities

CAN was designed in 1986 for a **closed in-vehicle network**. No authentication, encryption, or integrity checks exist.

**Current exposure**: OBD-II, telematics, Wi-Fi, Bluetooth, 5G → CAN is attack surface.

**Fundamental issues**:
- **No sender authentication**: Cannot verify who sent the message
- **No encryption**: Plaintext on bus
- **CRC is not security**: Detects transmission errors only, not tampering
- **No access control**: Physical connection → full access

### 1. Data Frame Tampering

Attacker injects forged frames (e.g., brake = 0%, speed = 0 km/h) via OBD-II or wireless. Receivers cannot tell legitimate from forged.

### 2. Bus-Off Attack (DoS)

Attacker sends opposite bits during victim’s Data Phase → Bit Error → TEC +8. Repeat → TEC > 255 → Bus-Off. Victim ECU is removed from the network.

### 3. Detection Difficulty

- No sender ID in frame
- Attacker can compute valid CRC
- Timing-based attacks (inject before legitimate TX) possible

---

## CAN Security Countermeasures

### 1. Intrusion Detection Systems (IDS)

- **Voltage-based**: ECU electrical fingerprint (transceiver, stub length) → detect spoofed ID
- **Timing-based**: Deviation from expected cycle time → suspicious

### 2. ECU Authentication

- **HMAC**: Secret key shared among ECUs, MAC in payload
- **SecOC (AUTOSAR)**: MAC + freshness value; better with CAN-FD (64B) for space

### 3. Future Direction

- **CAN-FD + SecOC**: Room for MAC + freshness
- **Automotive Ethernet**: TLS, firewall, central gateway
- **Secure Boot**: Verify ECU firmware integrity
