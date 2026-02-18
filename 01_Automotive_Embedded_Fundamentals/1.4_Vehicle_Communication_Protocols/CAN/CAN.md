# CAN & CAN-FD

---

## CAN 통신이란 무엇일까?

### 등장 배경

1980년대 초반, 자동차 안에 전자 장비(ECU)들이 폭발적으로 증가하기 시작했다. 엔진 제어, 창문, 에어컨, 오디오 등 기능이 늘어날수록 이들을 연결하는 배선도 함께 늘어났다.

**기존 방식의 문제: Point-to-Point 배선**

```
ECU A ──────── ECU B
  │
  └──────────── ECU C
  │
  └──────────── ECU D
  ...
```

- ECU가 10개 → 연결 전선 수십 개 필요
- ECU가 100개 → 차 안이 전선 뭉치(와이어링 하니스)로 가득 참
- 결과: 무게 증가, 생산 비용 급등, 유지보수 불가

**Bosch의 해결책 (1986년)**

> "복잡하게 따로따로 연결하지 말고, 굵은 통신선 하나(Bus)를 깔아놓고 다 같이 공유하자!"

```
ECU A ──┐
ECU B ──┤
ECU C ──┼──── CAN Bus (공유 통신선)
ECU D ──┤
ECU E ──┘
```

이것이 바로 **CAN(Controller Area Network)**이다.

---

## CAN 통신의 핵심: 방송 (Broadcast)

CAN을 이해하는 가장 중요한 키워드는 **'방송'**이다.

| 통신 방식 | 주소 체계 | 동작 방식 |
|----------|----------|----------|
| 인터넷 (TCP/IP) | 보내는 주소 + 받는 주소 | 지정된 목적지로만 전달 |
| 전화 | 발신 번호 + 수신 번호 | 1:1 통화 |
| **CAN** | **주소 없음, 메시지 ID만 존재** | **전체 방송, 필요한 노드가 수신** |

CAN 통신에는 '보내는 사람 주소'도 없고 '받는 사람 주소'도 없다. 오직 **'메시지의 내용(ID)'**만 있으며, 필요한 노드가 가져다 쓰고, 필요 없는 노드는 버린다.

---

## CAN의 핵심 특징

### 1. 버스 토폴로지 (Bus Topology)

중앙에 허브(Switch)나 라우터가 존재하는 것이 아니라, **하나의 긴 메인 버스(Main Bus)**에 제어기(Node)들이 **짧은 가지(Stub)**처럼 매달려 있는 구조이다.

```
                    CAN Bus (Main)
────────────────────────────────────────────────
    │          │          │          │
  ECU A      ECU B      ECU C      ECU D
 (Stub)     (Stub)     (Stub)     (Stub)
```

- **장점**: 배선이 획기적으로 줄어든다
- **주의**: Stub이 너무 길면 신호 반사가 생겨 통신 오류 발생

### 2. 멀티 마스터 (Multi-Master)

일반적인 통신(예: USB, SPI)은 마스터가 "송신하라"고 명령해야 슬레이브가 데이터를 보낼 수 있다. CAN은 모든 노드가 동등한 권한을 가진다.

| 구분 | 동작 |
|------|------|
| **버스가 비어있을 때** | 누구나(Any Node) 즉시 데이터 전송 가능 |
| **두 노드가 동시에 전송할 때** | 충돌(Collision) 발생 |
| **충돌 해결** | Bitwise Arbitration(우선순위 중재) 적용 → 뒤에서 상세 설명 |

### 3. ID 필터링 (ID Filtering)

버스에 수많은 메시지가 흘러도, 각 ECU는 **자신에게 필요한 메시지만 선택적으로 수신**한다.

```
버스에 흐르는 메시지:
[ID:0x100 엔진속도] [ID:0x200 변속기온도] [ID:0x300 휠속도] [ID:0x400 ...]

ECU A의 필터 설정: 0x100, 0x200만 수신
  → [ID:0x100] 수신  [ID:0x200] 수신  [ID:0x300] 무시  [ID:0x400] 무시

ECU B의 필터 설정: 0x300만 수신
  → [ID:0x100] 무시  [ID:0x200] 무시  [ID:0x300] 수신  [ID:0x400] 무시
```

각 제어기는 하드웨어적으로 **Mask & Filter**를 설정해둔다. 등록된 ID가 아니면 인터럽트를 발생시키지 않고 자동으로 버린다. 덕분에 CPU가 불필요한 데이터 처리에 리소스를 낭비하지 않는다.

---

## CAN Message Format and Data Frames

![CAN Frame Format](../assets/can_frame_format.png)

*이미지 출처: [CAN 통신 프로토콜 - MSS](https://mokpo.tistory.com/857)*

### CAN 프레임의 구조

위 이미지는 CAN 메시지 프레임의 구조를 송신(Transmitter)과 수신(Receiver) 관점에서 보여준다.

#### 프레임 필드 요약

![CAN Frame Fields](../assets/can_frame_table.png)

#### 프레임 구성 요소 상세

**1. SOF (Start of Frame)** - 1 bit
- 프레임의 시작을 알리는 신호이다
- 항상 Dominant(0) 비트이다
- 모든 노드를 동기화한다

**2. Arbitration Field (중재 필드)**
- **메시지 ID가 있는 필드**
- CAN 통신에서 메시지 ID는 메시지 고유의 이름일 뿐만 아니라, **CAN 버스에서 2개 이상의 메시지 충돌이 일어날 경우 중재에 사용되는 우선순위의 역할**도 가진다
- **Identifier (ID)**: 11 bits (Standard) 또는 29 bits (Extended)
  - 메시지의 우선순위를 결정한다
  - **ID 값이 낮을수록 높은 우선순위**를 가진다
- **RTR (Remote Transmission Request)**: 1 bit
  - Data Frame(0) 또는 Remote Frame(1)을 구분한다

**3. Control Field (제어 필드)** - 6 bits
- **메시지 제어에 필요한 비트 값을 가지고 있는 필드**
- **IDE (Identifier Extension)**: Standard(0) vs Extended(1) 구분
  - IDE 비트 값을 통해 프레임이 Standard Frame인지 Extended Frame인지 확인한다
- **r0/r1 (Reserved bits)**: 예약된 비트
- **DLC (Data Length Code)**: 4 bits
  - DLC 비트를 통해 메시지 데이터의 길이를 알려준다
  - 데이터 필드의 바이트 수를 표시한다 (0~8)

**4. Data Field (데이터 필드)** - 0~8 bytes (0~64 bits)
- **실질적인 통신 내용인 데이터가 있는 필드**이다
- **CAN 메시지의 경우, 최대 8 Byte까지의 데이터를 메시지에 실을 수 있다**
- 실제 전송할 페이로드 데이터이다
- DLC에서 지정한 길이만큼 전송된다
- 초록색으로 표시된 영역이다

**5. CRC Field (Check Field, 순환 중복 검사)** - 16 bits
- **변형된 데이터가 없는지 확인하는 CRC 값들이 있는 필드**
- **CRC Sequence**: 15 bits
  - 에러 감지를 위한 체크섬이다
  - 송신 데이터의 무결성을 검증한다
- **CRC Delimiter**: 1 bit (Recessive)

**6. ACK Field (확인 응답)** - 2 bits
- **메시지를 잘 수신했다는 것을 버스에 있는 다른 노드들에게 알려주는 값이 있는 필드**
- **ACK Slot**: 1 bit
  - 송신자는 Recessive(1)을 전송한다
  - 수신자가 정상 수신 시 Dominant(0)로 덮어쓴다
- **ACK Delimiter**: 1 bit (Recessive)

**7. EOF (End of Frame)** - 7 bits
- 7개의 연속된 Recessive(1) 비트이다
- 프레임의 끝을 표시한다

**8. IFS (Inter-Frame Space)** - 3 bits
- 프레임 간 최소 간격이다
- 다음 프레임 전송 전 대기 시간이다

#### 비트 값 표기
- **청록색 (0)**: Dominant 비트 (논리 0)
- **초록색 (0/1)**: Dominant 또는 Recessive (데이터에 따라 변함)
- **노란색 (1)**: Recessive 비트 (논리 1)

---

## CAN Data Frame 종류

### 1. Standard CAN Message Format

**메시지 ID(식별자)의 길이가 11 Bit인 형식**이다.

#### 특징
- 과거 11 Bit로 충분한 크기의 범위였다
- 시간이 흐르고 메시지가 더 많이 필요해지면서 29 Bit의 메시지 ID를 갖고 있는 Extended Frame이 생기게 되었다
- **IDE 비트가 0이면, 프레임이 Standard Frame Format**이다

#### Arbitration Field (중재 필드)
- **ID 11비트**와 **RTR 비트**까지의 필드 영역이다
- **Bitwise Arbitration 단계**에서 RTR 비트까지 포함해 우선순위를 결정한다
- **같은 ID를 가지고 있는 Frame이 버스에서 충돌**난다면, **RTR 비트가 dominant(0)인 Frame이 우위**를 가지고 메시지를 전송한다

#### 프레임 구조
```
┌───┬────────────┬─────┬─────────┬──────────┬─────┬─────┬─────┬─────┐
│SOF│    ID      │ RTR │ Control │   Data   │ CRC │ ACK │ EOF │ IFS │
│ 1 │  11 bits   │  1  │ 6 bits  │ 0-8 Byte │ 16  │  2  │  7  │  3  │
└───┴────────────┴─────┴─────────┴──────────┴─────┴─────┴─────┴─────┘
```

---

### Bitwise Arbitration (비트 단위 중재)

#### CAN 프레임 형식의 의미

**CAN 통신에서 요구하는 CAN 통신 프레임을 만족해야 제어기들 간에 데이터를 전송할 수 있다.** 쉽게 말해, **서로 데이터를 어떻게 주고받을지 약속을 정하는 것**과 같다.

**CAN 통신은 여러 제어기들이 신호를 함께 보내고, 이를 피드백 받으면서 진행된다.** 하지만 동시에 여러 제어기들이 신호를 송신한다면 어떻게 우선순위를 정하는지 알아보자.

#### CSMA/CD+AMP: CAN의 매체 접근 방식

CAN은 **CSMA/CD+AMP** 방식으로 버스 접근 권한을 관리한다. 이더넷의 CSMA/CD 개념과 용어를 공유하지만, 작동 방식은 근본적으로 다르다.

**CAN이 독자적으로 고안한 방식**이며, 이더넷에서 차용한 것이 아니다. 다만 개념적 유사성 때문에 같은 용어를 사용할 뿐이다.

| 구성 요소 | 전체 명칭 | CAN에서의 의미 |
|----------|----------|--------------|
| **CS** | Carrier Sense | 전송 전, 버스가 Idle 상태인지 확인한다 |
| **MA** | Multiple Access | 모든 노드가 Master-Slave 관계 없이 동등하게 접근 가능하다 |
| **CD** | Collision Detection | 동시 전송 시 충돌을 비트 단위로 실시간 감지한다 |
| **AMP** | Arbitration on Message Priority | 충돌 발생 시 ID가 낮은(우선순위 높은) 메시지가 자동으로 승리한다 |

**이더넷 CSMA/CD vs CAN CSMA/CD+AMP**:

| 항목 | 이더넷 (CSMA/CD) | CAN (CSMA/CD+AMP) |
|------|-----------------|-------------------|
| **충돌 결과** | 파괴적 (Destructive): 둘 다 전송 중단, 재전송 | 비파괴적 (Non-Destructive): 우승 노드는 계속 전송 |
| **우선순위** | 없음 (모두 동등하게 경쟁) | ID 값이 낮을수록 높은 우선순위 |
| **재전송** | 충돌 시 양쪽 모두 재전송 필요 | 우승 노드는 재전송 없이 1회 전송으로 완료 |
| **지연 시간** | 충돌이 잦으면 예측 불가 | 최고 우선순위 메시지는 항상 일정한 지연 보장 |
| **주요 용도** | 사무실 네트워크, 대용량 데이터 | 자동차 제어, 공장 자동화 |

#### 버스 Idle 판정: CS(Carrier Sense)의 실제 동작

단순히 "버스가 비어있는지 확인"하는 것이 아니라, **규격에 정의된 정확한 조건**을 만족해야 한다.

```
CAN 버스 Idle 판정 조건:
연속 11개의 Recessive 비트 확인 필수

구성:
┌─────────────────────────────────────────────────────────┐
│  EOF      │ ACK Del  │       IFS        │   Bus Idle    │
│  7 bits   │  1 bit   │    3 bits        │   → Idle!     │
│ (Recess.) │(Recess.) │   (Recess.)      │               │
└─────────────────────────────────────────────────────────┘
              ↑ 11개 연속 Recessive = 이전 프레임 완전히 종료

왜 11개인가?
- EOF(7) + ACK Delimiter(1) + IFS(3) = 11 bits
- 이 조건이 충족되기 전에는 전송 시도 금지
- 전 노드가 이전 프레임이 끝났음을 완전히 확인하기 위한 안전 장치
```

**IFS (Interframe Space) 역할**:

```
프레임 종료 직후 상태:
[전송 중] → [EOF 7 bits] → [ACK Del] → [IFS 3 bits] → [Bus Idle]
                                              ↑
                               이 구간에서는 새 전송 시작 불가!
                               수신 버퍼 정리, 에러 카운터 업데이트 시간

IFS 이후:
버스가 Idle → 전송 대기 중인 모든 노드가 동시에 SOF 비트 전송 시작
              → Arbitration 시작!
```

#### 동시 전송 시 충돌 해결 메커니즘

**상황**: 여러 ECU가 동시에 CAN 버스 Idle을 감지하고 동시에 전송을 시도한다.

**해결책**: **Bitwise Arbitration (비트 단위 중재)** - CAN의 가장 핵심적인 기술이다.

#### 중재 원칙

| 신호 상태 | 전기적 레벨 | 의미 | 우선순위 |
|----------|-----------|------|---------|
| **Dominant (우성)** | LOW (0V) | 논리 **0** | **높음** |
| **Recessive (열성)** | HIGH (3.3V/5V) | 논리 **1** | 낮음 |

**핵심**: 
- **신호가 HIGH이면 recessive (열성), LOW이면 dominant (우성)**이다
- **Dominant가 Recessive를 이긴다** (전기적으로 LOW가 HIGH를 덮어쓴다)

#### Wired-AND 물리적 특성

**왜 Dominant(0)가 Recessive(1)를 덮어쓰는가?**

CAN 버스는 **Wired-AND** 논리 구조를 가진다. 이는 CAN 버스의 전기적 특성에서 비롯된 매우 중요한 개념이다.

**전기적 동작 원리**:

```
Recessive 상태 (기본 상태):
- CAN_H ≈ 2.5V
- CAN_L ≈ 2.5V
- 차동 전압 (CAN_H - CAN_L) ≈ 0V
- 논리적으로 '1'을 의미

Dominant 상태 (능동 구동):
- CAN_H ≈ 3.5V  (상승)
- CAN_L ≈ 1.5V  (하강)
- 차동 전압 (CAN_H - CAN_L) ≈ 2V
- 논리적으로 '0'을 의미
```

**Wired-AND의 핵심 메커니즘**:

| 상황 | NODE A | NODE B | 버스 상태 | 결과 |
|------|--------|--------|-----------|------|
| 둘 다 Recessive | 1 (전압 유지) | 1 (전압 유지) | Recessive (1) | 버스는 Recessive |
| A만 Dominant | 0 (능동 구동) | 1 (전압 유지) | Dominant (0) | **Dominant 승리** |
| 둘 다 Dominant | 0 (능동 구동) | 0 (능동 구동) | Dominant (0) | 버스는 Dominant |

**왜 이런 현상이 발생하는가?**

1. **Recessive는 "수동적 상태"**
   - Transceiver가 아무것도 하지 않는 상태
   - 버스 종단 저항(120Ω)에 의해 CAN_H와 CAN_L이 모두 2.5V로 유지됨
   - 다른 노드가 신호를 보내면 그대로 따라감

2. **Dominant는 "능동적 상태"**
   - Transceiver가 능동적으로 CAN_H를 HIGH로, CAN_L을 LOW로 구동함
   - 전압을 **강제로 변경**하는 상태

3. **물리적 법칙: "능동 구동이 수동 유지를 이긴다"**
   - 한 노드가 버스를 Dominant로 구동하면, 다른 모든 Recessive 노드는 그 전압을 따를 수밖에 없음
   - 이는 전기회로의 기본 원리: **낮은 임피던스가 높은 임피던스를 지배함**

**예시: 3개 노드 동시 전송**

```
시간 t1: Bit 5 전송 중
NODE 1: Recessive(1) 전송 → Transceiver OFF → 버스 전압 유지
NODE 2: Recessive(1) 전송 → Transceiver OFF → 버스 전압 유지
NODE 3: Dominant(0) 전송  → Transceiver ON → CAN_H를 3.5V, CAN_L을 1.5V로 강제 구동

결과: 버스 상태 = Dominant(0)
      NODE 1, 2는 버스를 읽어보니 0이므로 "나는 1을 보냈는데 버스는 0이네? 탈락!"
```

**Wired-AND가 Arbitration을 가능하게 하는 이유**

- **비파괴적 충돌**: 여러 노드가 동시에 전송해도 데이터가 손실되지 않음
- **즉각적인 우선순위 판정**: 전기적 특성으로 자동으로 우선순위가 결정됨
- **하드웨어 레벨 중재**: 소프트웨어 개입 없이 물리 계층에서 해결됨

이것이 바로 CAN 통신이 **"충돌 없는 중재(Collision-Free Arbitration)"**를 달성하는 핵심 원리이다. 이더넷의 CSMA/CD처럼 충돌 후 재전송이 필요 없으며, 실시간 통신에 매우 유리하다.

#### Bitwise Arbitration 동작 과정

**단계별 설명**:

1. **모든 노드가 동시에 전송 시작**
   - SOF 비트(Dominant)를 동시에 전송한다
   
2. **Identifier를 비트 단위로 비교**
   - MSB(Most Significant Bit)부터 순차적으로 비교한다
   - 각 노드는 자신이 보낸 비트와 버스 상태를 실시간으로 비교한다

3. **Recessive를 보낸 노드는 탈락**
   - 자신이 Recessive(1)를 보냈는데 버스가 Dominant(0)이면 → 다른 노드가 우선순위가 높음을 인식
   - 즉시 전송을 중지하고 수신 모드로 전환한다

4. **마지막까지 남은 노드가 승리**
   - 가장 낮은 ID를 가진 노드가 전송권을 획득한다
   - 탈락한 노드들은 다음 기회를 기다린다

#### 실제 예시: 3개 노드의 경쟁

**상황**: NODE 1, NODE 2, NODE 3이 동시에 전송을 시도한다.

**각 노드의 Identifier**:

| Bit 위치 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---------|----|----|----|----|----|----|----|----|----|----|---|
| **NODE 1** | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | **1** | 0 | 0 |
| **NODE 2** | 0 | 0 | 0 | 1 | 1 | **1** | 0 | 0 | 0 | 0 | 1 |
| **NODE 3** | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | **0** | 1 | 1 |
| **버스 상태** | 0 | 0 | 0 | 1 | 1 | **0** | 0 | 1 | **0** | 1 | 1 |

**중재 과정 (시간 순)**:

```
┌─────────┬──────────────────────────────────────────────────┐
│ Bit 위치 │              중재 과정                             │
├─────────┼──────────────────────────────────────────────────┤
│ 10~6    │ [O] 모든 노드 동일 (0,0,0,1,1)                      │
│         │ → 계속 전송                                         │
├─────────┼──────────────────────────────────────────────────┤
│ Bit 5   │ NODE 2: 1 (Recessive) [X]                          │
│         │ NODE 1, 3: 0 (Dominant) [O]                         │
│         │ → 버스: 0 (Dominant 우선)                          │
│         │ → NODE 2 탈락! "내가 1을 보냈는데 버스는 0이네?"    │
│         │ → NODE 2는 전송 중지, 수신 모드로 전환              │
├─────────┼──────────────────────────────────────────────────┤
│ 4~3     │ [O] NODE 1, 3 동일 (0,1)                           │
│         │ → 계속 전송                                         │
├─────────┼──────────────────────────────────────────────────┤
│ Bit 2   │ NODE 1: 1 (Recessive) [X]                          │
│         │ NODE 3: 0 (Dominant) [O]                            │
│         │ → 버스: 0 (Dominant 우선)                          │
│         │ → NODE 1 탈락! "내가 1을 보냈는데 버스는 0이네?"    │
│         │ → NODE 1은 전송 중지, 수신 모드로 전환              │
├─────────┼──────────────────────────────────────────────────┤
│ 1~0     │ [승리] NODE 3만 남음                                   │
│         │ → NODE 3이 전송권 획득! 나머지 프레임 계속 전송     │
└─────────┴──────────────────────────────────────────────────┘
```

**최종 우선순위 (ID 값 기준)**:
```
NODE 3 (ID: 00011001011₂ = 203₁₀)  ← [1순위] 최고 우선순위 (전송 완료)
  ↓
NODE 1 (ID: 00011001100₂ = 204₁₀)  ← [2순위] (재전송 대기)
  ↓
NODE 2 (ID: 00011100001₂ = 225₁₀)  ← [3순위] (재전송 대기)
```

#### 시각화: 타임라인

```
시간 →
          Bit 10-6        Bit 5              Bit 4-3        Bit 2              Bit 1-0
NODE 1:  ━━━━━━━━━━━━→  ━━━━━━━━━━━━→  ━━━━━━━━━━━━→  [X] 탈락
NODE 2:  ━━━━━━━━━━━━→  [X] 탈락
NODE 3:  ━━━━━━━━━━━━→  ━━━━━━━━━━━━→  ━━━━━━━━━━━━→  ━━━━━━━━━━━━→  [승리]

버스:    [0][0][0][1][1] [0]            [0][1]         [0]            [1][1]
```

#### RTR 비트도 중재에 참여한다

ID 비트 비교가 끝난 후, **RTR(Remote Transmission Request) 비트도 중재 대상**이 된다.

```
중재 순서:
1단계: Identifier (11-bit or 29-bit)  ← ID 값으로 우선순위 결정
2단계: RTR 비트                        ← 같은 ID면 RTR로 최종 결정

RTR 비트 값:
- RTR = 0 (Dominant): Data Frame     → 우선순위 높음
- RTR = 1 (Recessive): Remote Frame  → 우선순위 낮음
```

**왜 Data Frame이 Remote Frame보다 우선순위가 높은가?**

```
예시: 두 노드가 동일한 ID(0x100)로 동시에 전송

노드 A: Data Frame   (RTR = 0, Dominant)   → 실제 데이터 전송
노드 B: Remote Frame (RTR = 1, Recessive)  → 데이터 요청

ID 11비트 모두 동일: 0 0 0 0 0 0 1 0 0 0 0
RTR 비트:
  노드 A = 0 (Dominant)  → 버스에서 승리
  노드 B = 1 (Recessive) → 탈락

결과:
- 노드 A의 Data Frame이 전송됨
- 노드 B는 자신이 요청하려던 데이터를 수신 모드로 그냥 받아감!

논리:
"데이터를 요청하려 했는데, 이미 그 데이터를 보내고 있는 노드가 있네?
 그냥 받으면 되잖아!" → 효율적인 설계
```

#### 중재 후 탈락 노드의 처리

**탈락한 노드들의 처리**:

1. **즉시 수신 모드로 전환 (핵심)**

```
중요한 점:
탈락 노드는 중재 중 이미 버스를 관찰하고 있었다.
탈락 순간부터 수신 모드로 전환하면
우승 노드의 나머지 프레임을 그대로 수신할 수 있다.

예시:
NODE 2가 Bit 5에서 탈락 → 수신 모드 전환
NODE 3이 계속 전송하는 Data Field, CRC, ACK를
NODE 2가 정상적으로 수신!

의미:
- 탈락해도 데이터가 사라지지 않음 (Non-Destructive)
- 자신이 원하던 데이터를 우연히 받을 수도 있음
- 우승 노드는 단 1번의 전송으로 모든 노드에 브로드캐스트 완료
```

2. **재전송 대기**
   - 현재 전송이 끝나고 버스 Idle(11 Recessive)이 감지되면 다시 전송 시도
   - 동일한 Arbitration 과정 반복

3. **무손실 보장**
   - 충돌로 인한 데이터 손실이 없다
   - 모든 메시지는 결국 전송된다 (우선순위 순서대로)

#### 결정론적 지연 시간 (Deterministic Latency)

CSMA/CD+AMP의 가장 중요한 특성 중 하나이다.

```
이더넷(CSMA/CD):
- 충돌 발생 → 랜덤 대기 시간 후 재전송
- 충돌이 잦을수록 지연 시간 예측 불가
- "최악의 경우 언제 전송되는지 모른다"
- → 자동차 안전 시스템에 사용 불가!

CAN(CSMA/CD+AMP):
- 최고 우선순위 메시지(가장 낮은 ID)는
  버스 Idle 직후 → Arbitration 승리 → 즉시 전송 완료
- 전송 지연 = IFS 시간(고정) + 자신의 프레임 전송 시간(고정)
- 이 값이 항상 동일! → "결정론적(Deterministic)"

실제 계산 예시 (500 kbps):
- IFS: 3 bits = 6 μs
- Standard Frame (8 bytes): 약 130 μs
- 최고 우선순위 메시지 최대 지연: 6 + 130 = 136 μs (항상 일정)
```

**자동차 안전 설계에서의 의미**:

```
우선순위 설계 예시:
ID 0x001 : 에어백 전개 신호          ← 최고 우선순위 (가장 낮은 ID)
ID 0x010 : 브레이크 제어 신호
ID 0x020 : ABS 제어 신호
ID 0x100 : 엔진 RPM 신호
...
ID 0x700 : 에어컨 온도 신호          ← 낮은 우선순위

ISO 26262 (기능 안전) 요구사항:
- ASIL D 시스템 (에어백, 브레이크)은 최악 응답 시간이 보장되어야 함
- CAN의 결정론적 지연 덕분에 이 요구사항 만족 가능
- 이더넷으로는 동일한 보장이 불가능 (별도의 QoS 메커니즘 필요)
```

#### Arbitration의 장점

| 장점 | 설명 |
|------|------|
| **결정적(Deterministic)** | 우선순위가 명확하게 정해진다 (ID가 낮을수록 높은 우선순위) |
| **무손실(Lossless)** | 충돌이 발생해도 데이터가 손실되지 않는다 (재전송 보장) |
| **실시간성** | 높은 우선순위 메시지는 지연 없이 즉시 전송된다 |
| **효율적** | 버스가 비어있을 때 즉시 전송 가능 (폴링 불필요) |
| **확장성** | 노드를 추가해도 중재 메커니즘은 동일하게 작동한다 |
| **Non-Destructive** | 우승 노드는 재전송 없이 1회 전송으로 완료, 탈락 노드도 수신 가능 |

### 2. Extended CAN Message Format

**과거 Standard Frame의 11 Bit로 충분한 양을 담을 수 있던 것과 달리, 시대가 발전함에 따라 더 많은 양을 처리해야 할 상황이 오게 되었다.** 총 **29 Bit 길이의 ID를 사용**해서 더 많은 범위를 처리할 수 있다.

#### 특징
- **IDE 비트가 1이면 Extended Frame Format**이다
- 11 Bit Base ID + 18 Bit Extended ID = **29 Bit 총 식별자**

#### 추가 필드
- **SRR (Substitute Remote Request)**: Standard Frame의 RTR을 대신한다
- **IDE (Identifier Extension Bit)**: Extended ID를 의미한다 (1로 설정)

#### 프레임 구조
```
┌───┬─────────┬─────┬─────┬──────────────┬─────┬─────────┬──────────┬─────┬─────┬─────┬─────┐
│SOF│Base ID  │ SRR │ IDE │Extended ID   │ RTR │ Control │   Data   │ CRC │ ACK │ EOF │ IFS │
│ 1 │ 11 bits │  1  │  1  │   18 bits    │  1  │ 6 bits  │ 0-8 Byte │ 16  │  2  │  7  │  3  │
└───┴─────────┴─────┴─────┴──────────────┴─────┴─────────┴──────────┴─────┴─────┴─────┴─────┘
```

### 3. Remote CAN Message Format

**Remote Frame은 데이터 필드를 가지고 있지 않은 프레임**이다.

#### 용도
- **메시지를 제대로 수신하지 못해서 해당 메시지의 재전송이 필요한 경우** 전송되는 프레임이다
- **다른 노드로부터 데이터 전송 요구를 알리는 프레임**이다
- 모든 데이터를 정확히 수신해야 하거나, 대용량의 Data가 송수신되는 **비행기 혹은 선박 업계에서 사용**된다

#### 특징
- **데이터 요구를 나타내는 RTR 비트가 'r'(Recessive, 1)로 설정**되어 있다
- **Data Field가 없다** (DLC는 요청하는 데이터 길이를 나타냄)

#### 프레임 구조
```
┌───┬────────────┬─────┬─────────┬─────┬─────┬─────┬─────┐
│SOF│    ID      │ RTR │ Control │ CRC │ ACK │ EOF │ IFS │
│ 1 │  11 bits   │ 1(r)│ 6 bits  │ 16  │  2  │  7  │  3  │
└───┴────────────┴─────┴─────────┴─────┴─────┴─────┴─────┘
                           (No Data Field)
```

### 4. Error CAN Message Format

**CAN에서 정의된 Error가 감지되면 전송**되는 프레임이다.

#### Error Flag 종류

| Error Flag 종류 | 설명 | 구성 |
|----------------|------|------|
| **Active Error Flag** | Error Active 상태의 노드가 전송 | 6개의 연속된 Dominant Bits |
| **Passive Error Flag** | Error Passive 상태의 노드가 전송 | 6개의 연속된 Recessive Bits |

#### Error Frame 구성
```
┌──────────────────┬───────────────────┐
│   Error Flag     │ Error Delimiter   │
│   (6 bits)       │   (8 bits)        │
│  Dominant or     │  8 Recessive bits │
│  Recessive       │                   │
└──────────────────┴───────────────────┘
```

#### Superposition (중첩)
- **Error Frame의 Bit Stuffing 오류가 감지된 다른 Node들의 Error Frame 전송으로 발생**한다
- 여러 노드가 동시에 Error를 감지하면 Error Flag가 중첩되어 6비트 이상의 Dominant 비트가 연속될 수 있다

#### Error Delimiter
- **8개의 연속된 Recessive Bits**로 구성된다
- Error Frame의 끝을 표시한다

#### Error 상태 관리

| 상태 | 조건 | 동작 |
|------|------|------|
| **Error Active** | TEC < 128, REC < 128 | Active Error Flag 전송 가능 |
| **Error Passive** | TEC ≥ 128 또는 REC ≥ 128 | Passive Error Flag만 전송 가능 |
| **Bus-Off** | TEC > 255 | 버스에서 완전히 차단됨 |

*TEC: Transmit Error Counter, REC: Receive Error Counter*

## CAN Bus Topology

![CAN Bus Topology](../assets/can_bus_topology.png)

### 물리적 네트워크 구조

위 다이어그램은 CAN 버스의 물리적 토폴로지를 보여준다.

#### 주요 구성 요소
- **Linear Bus Topology**: 모든 노드가 하나의 버스 라인에 연결된다
- **Termination Resistors (120Ω)**: 
  - 버스의 **양 끝단**에 필수적으로 설치된다
  - 신호 반사를 방지하여 통신 품질을 향상시킨다
  - 120Ω 저항 2개가 병렬로 연결되어 60Ω 임피던스를 형성한다

#### 네트워크 특징
- **Multi-drop Connection**: 여러 ECU/노드가 동일한 버스에 병렬로 연결된다
- **Two-wire Differential**: CAN_H (High)와 CAN_L (Low) 신호선을 사용한다
- **Bus Length**: 최대 40m @ 1 Mbps (속도에 따라 가변)
- **Number of Nodes**: 이론상 최대 2032개, 실제로는 약 30-64개이다

#### 실제 차량 적용
- 각 ECU는 짧은 스터브 라인으로 메인 버스에 연결된다
- Flight Computer/Gateway가 중앙 허브 역할을 한다
- 물리적 배선을 최소화하여 무게와 비용을 절감한다

---

### CAN Transceiver 구조

![CAN Transceiver](../assets/can_transceiver.png)

#### 역할 분담: 생각하는 놈과 말하는 놈

CAN 통신 구조는 **"생각하는 놈(MCU)"**과 **"말하는 놈(Transceiver)"**이 분리된 형태이다.

##### MCU (Microcontroller Unit) - "생각하는 놈"

| 항목 | 내용 |
|------|------|
| **역할** | 데이터(Payload)를 생성하고, 프로토콜 규칙(ID, CRC 등)을 관리한다 |
| **언어** | 디지털 로직 신호 (TTL/CMOS Level) |
| **사용 핀** | CAN_TX (송신), CAN_RX (수신) |
| **전압** | 0V 또는 3.3V/5V (MCU 전원에 따라 다름) |

##### CAN Transceiver - "말하는 놈"

| 항목 | 내용 |
|------|------|
| **역할** | MCU가 전달한 디지털 신호를 **전기적인 차동 신호(Differential Signal)**로 변환하여 버스로 전송한다. 반대로 버스의 전압 차를 읽어 디지털 신호로 변환 후 MCU에게 전달한다 |
| **언어** | 전압 차이 (Differential Voltage) |
| **사용 핀** | CAN_H, CAN_L |
| **전압** | 1.5V ~ 3.5V (일반적인 High Speed CAN 기준) |

#### 신호 변환 과정 (Signal Conversion)

MCU와 트랜시버 사이에서 데이터가 어떻게 변환되는지 매칭해보면 개념이 명확해진다.

##### 전위차를 통한 데이터 전달

**CAN 통신은 두 라인의 전위차를 통해 데이터를 전달**한다.

| 신호 상태 | CAN_H 전압 | CAN_L 전압 | 전위차 (CAN_H - CAN_L) | 의미 |
|----------|-----------|-----------|---------------------|------|
| **Recessive (열성)** | 2.5V | 2.5V | **0V (전위차 없음)** | 논리 **1** |
| **Dominant (우성)** | 3.5V | 1.5V | **2V (전위차 있음)** | 논리 **0** |

**핵심**: CAN H는 **2.5V~3.5V** 전압을, CAN L는 **2.5V~1.5V** 전압을 사용한다. **CAN H와 CAN L의 전위차가 없을 때는 recessive (열성)**, **전위차가 있을 때는 dominant (우성)**이라고 표현한다.

##### MCU → CAN Bus 송신 과정

| MCU 상태 (TX) | FET 상태 | CAN_H 전압 | CAN_L 전압 | 버스 상태 | 논리값 |
|--------------|---------|-----------|-----------|---------|-------|
| **HIGH** | 비활성화 | 2.5V (풀업 저항) | 2.5V (풀업 저항) | **Recessive** | **1** |
| **LOW** | 활성화 | 5V (또는 3.5V) | GND (또는 1.5V) | **Dominant** | **0** |

**동작 원리**:
1. **MCU의 TX에서 HIGH 신호를 보내면**
   - FET는 **비활성화**된다
   - 2.5V **풀업 저항**에 의해 CAN H와 CAN L 모두 **2.5V**가 된다
   - 전위차 없음 → **Recessive (1)**

2. **MCU의 TX에서 LOW 신호를 보내면**
   - FET는 **활성화**된다
   - CAN H는 **5V** (또는 3.5V), CAN L는 **GND** (또는 1.5V) 전위가 된다
   - 전위차 발생 → **Dominant (0)**

##### CAN Bus → MCU 수신 과정

**CAN BUS의 CAN H와 CAN L 신호가 CAN 트랜시버를 통해 recessive인지 dominant인지 판단**한다.

| 버스 상태 | CAN_H - CAN_L | 트랜시버 판단 | RX 출력 (MCU로) | 논리값 |
|---------|--------------|-------------|----------------|-------|
| **Recessive** | 0V (전위차 없음) | Recessive 감지 | **HIGH** | **1** |
| **Dominant** | ~2V (전위차 있음) | Dominant 감지 | **LOW** | **0** |

**동작 원리**:
- **CAN 트랜시버의 RX**를 통해:
  - **Recessive**이면 **HIGH** 신호를 MCU에 전달한다
  - **Dominant**이면 **LOW** 신호를 MCU에 전달한다

##### 신호 변환 요약표

| MCU 상태 (Logic) | 핀 상태 (TX) | 트랜시버 동작 | 버스 상태 (CAN Bus) | 전위차 |
|------------------|-------------|--------------|-------------------|-------|
| **Logic 0 (Dominant)** | 0V (Low) | FET 활성화 → 전압 차 발생 | CAN_H: 3.5V / CAN_L: 1.5V | **2V** |
| **Logic 1 (Recessive)** | 3.3V/5V (High) | FET 비활성화 → 풀업 저항 | CAN_H: 2.5V / CAN_L: 2.5V | **0V** |

**주의**: MCU의 CAN_TX 핀이 **0V(Low)**일 때가 버스에서는 **Dominant(우성, 0)**가 된다. (Active Low 개념과 유사하다)

#### 구성 요소

**1. Controller (MCU)**
- CAN 프로토콜을 처리하는 마이크로컨트롤러이다
- **TX (Transmit)**: 송신 신호를 Transceiver로 전달한다
- **RX (Receive)**: Transceiver로부터 수신 신호를 받는다

**2. CAN Transceiver**
- **물리 계층(Physical Layer) 변환**을 담당한다
- Controller의 디지털 신호를 차동 신호로 변환한다
- 두 개의 차동 증폭기(Differential Amplifier)로 구성된다
  - **송신 증폭기**: TX 신호를 CAN_H와 CAN_L로 변환한다
  - **수신 증폭기**: CAN_H와 CAN_L의 차동 신호를 RX로 변환한다

**3. CAN Bus (CAN_H, CAN_L)**
- **차동 신호선(Differential Pair)**이다
- 노이즈에 강한 통신을 제공한다

#### 차동 신호의 장점

| 장점 | 설명 |
|------|------|
| **노이즈 저항성** | 외부 노이즈가 CAN_H와 CAN_L에 동일하게 영향을 주므로 차동 계산 시 상쇄됨 |
| **전자기 간섭 감소** | Twisted Pair 케이블 사용으로 EMI 최소화 |
| **긴 거리 통신** | 신호 감쇠에 강하여 최대 40m까지 통신 가능 |
| **높은 신뢰성** | 자동차의 열악한 전기적 환경에서도 안정적 동작 |

#### 대표적인 CAN Transceiver IC

| 제조사 | 모델 | 특징 |
|--------|------|------|
| **Texas Instruments** | SN65HVD230 | 3.3V 동작, 저전력 |
| **NXP** | TJA1050 | 5V 동작, 산업 표준 |
| **Microchip** | MCP2551 | 5V 동작, 고신뢰성 |
| **Infineon** | TLE9251VSJ | 차량용, AEC-Q100 인증 |

#### 실제 연결 예시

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

### 왜 굳이 트랜시버를 따로 쓸까?

MCU 내부에 트랜시버를 통합하면 편리하겠지만, 굳이 칩을 분리하여 사용하는 이유는 다음과 같다.

#### 1. 전압 레벨 차이

**문제점**
- MCU는 보통 **3.3V나 5V 저전압**으로 동작한다
- CAN 버스는 외부 노이즈나 **배터리 단락(Short)** 등으로 인해 **고전압이 유입될 위험**이 있다

**해결책**
- Transceiver가 중간에서 전압 레벨을 변환한다
- MCU는 안전한 저전압 영역에서만 동작한다

#### 2. 보호 (Protection)

**MCU 보호 메커니즘**
- 외부에서 **전기 충격(ESD, Surge)**이 발생할 경우 **트랜시버만 손상**되고 끝난다
- 즉, 고가의 **MCU(두뇌)를 보호하기 위한 방패막이(Buffer)** 역할도 수행한다

**비용 절감 효과**
```
트랜시버 손상 (교체 비용: 수백 원~수천 원)
    vs
MCU 손상 (교체 비용: 수만 원~수십만 원)
```

#### 3. 설계 유연성

**장점**

| 측면 | 설명 |
|------|------|
| **교체 용이성** | Transceiver만 교체하여 다른 CAN 규격(Low Speed, High Speed, CAN-FD) 지원 가능 |
| **디버깅** | 문제 발생 시 Transceiver와 MCU 중 어느 쪽 문제인지 쉽게 파악 가능 |
| **표준화** | 동일한 MCU로 여러 종류의 Transceiver를 사용하여 다양한 차량 플랫폼 지원 |

#### 4. 전기적 특성 최적화

**Transceiver의 특화 기능**
- **차동 신호 생성**: 정밀한 타이밍과 전압 제어
- **Bus 충돌 감지**: 여러 노드의 동시 전송 감지
- **슬로프 제어**: EMI 최소화를 위한 신호 상승/하강 시간 제어
- **단락/단선 감지**: 버스 이상 상태 모니터링

---

## CAN 통신의 에러 처리

### 에러 검출 메커니즘

**에러가 발생되면 에러 프레임이 전송된다.** 에러 프레임으로 전송 실패를 인식하면 재전송의 기회를 기다린다.

#### CAN 에러 종류

| 에러 종류 | 설명 | 발생 원인 |
|----------|------|-----------|
| **BIT 에러** | 송신 bit와 수신 bit가 상이한 경우 | 버스 충돌, 노이즈 |
| **ACK 에러** | 수신 장치가 응답이 없을 때 | 통신 선로가 끊기거나 접촉 불량인 경우 |
| **FORMAT 에러** | CRC Delimiter, ACK Delimiter, EOF 영역에 0 (dominant) 값이 나타난 경우 | 프레임 형식 위반 |
| **STUFF 에러** | Bit Stuffing 규칙이 맞지 않은 경우 | 5개 연속 동일 비트 후 반대 비트 없음 |
| **CRC 에러** | CRC가 맞지 않은 경우 | 데이터 전송 중 오류, 비트 변형 |

#### Bit Stuffing 규칙

CAN 프로토콜은 **5개의 동일한 비트가 연속되면, 반대 비트를 자동 삽입**한다.

**목적**: 
- 동기화 유지 (긴 연속 비트로 인한 동기 손실 방지)
- Bit Stuffing 오류 검출

**예시**:
```
원본 데이터:     1 1 1 1 1 0 0 0 0 0 1
                 └─────┘       └─────┘
                  5개 연속      5개 연속
                     ↓             ↓
Stuffing 적용:    1 1 1 1 1 [0] 0 0 0 0 0 [1] 1
                            ↑           ↑
                         자동 삽입    자동 삽입
```

### 에러 카운터 (Error Counter)

CAN 제어기 내부에는 **송신 에러 카운터(TEC)**와 **수신 에러 카운터(REC)**가 각각 있다.

#### 카운터 증감 규칙

| 상황 | TEC 변화 | REC 변화 |
|------|---------|---------|
| **송신 에러 발생** | +8 | - |
| **수신 에러 발생** | - | +1 |
| **정상 전송 완료** | -1 | -1 |
| **정상 수신 완료** | - | -1 (조건부) |

**왜 송신 에러가 +8인가?**
- 송신 에러는 더 심각하게 취급된다 (잘못된 신호를 계속 보내면 전체 네트워크 방해)
- 빠르게 Bus-Off로 전환하여 문제 노드를 격리한다

### 에러 상태 (Error State)

![CAN Error States](../assets/can_error_states.png)

*이미지 출처: [CAN 통신의 개요 - 메카트로닉스 공부하기](https://m.blog.naver.com/lagrange0115/221941482740)*

CAN 노드는 에러 카운터 값에 따라 3가지 상태를 가진다.

#### 1. Error Active (정상 상태)

**조건**:
- TEC ≤ 127 **AND** REC ≤ 127

**동작**:
- 정상적으로 송수신 가능하다
- 에러 감지 시 **Active Error Flag** 전송 (6개 연속 Dominant 비트)
- Active Error Flag는 다른 노드에게 "에러가 발생했다!"고 알린다

**특징**:
- 초기 상태이다
- 에러 없이 성공적으로 전달이 완료되면 카운터가 1씩 감소한다
- 정상 상태로 복구 가능하다

#### 2. Error Passive (경고 상태)

**조건**:
- TEC > 127 **OR** REC > 127
- TEC ≤ 255 **AND** REC ≤ 255

**동작**:
- 송수신은 가능하지만 제약이 있다
- 에러 감지 시 **Passive Error Flag** 전송 (6개 연속 Recessive 비트)
- Passive Error Flag는 다른 노드를 방해하지 않는다 (Recessive이므로 다른 신호에 덮어써짐)

**특징**:
- **문제가 있는 노드**임을 나타낸다
- 전송 후 추가 대기 시간이 필요하다 (Suspend Transmission: 8 bit time)
- 에러가 줄어들면 Error Active로 복귀 가능하다

#### 3. Bus-Off (차단 상태)

**조건**:
- TEC > 255

**동작**:
- **해당 노드를 CAN 망에서 완전히 끊어버린다**
- 더 이상 송수신 불가능하다
- 버스에 영향을 주지 않는다

**복구 방법**:
- **128번의 연속 11개 Recessive 비트**를 감지해야 한다 (매우 긴 시간)
- 또는 **하드웨어 리셋** (MCU 재시작)

**목적**:
- 결함이 있는 노드가 버스를 계속 방해하는 것을 방지한다
- 네트워크 전체의 안정성을 보호한다

### 에러 상태 천이 다이어그램

```
        ┌──────────────────────┐
        │   RESET / INIT       │
        └──────────┬───────────┘
                   ↓
        ┌──────────────────────┐
        │   Error Active       │  ← 초기 상태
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
        │    Bus-Off           │  ← 네트워크 차단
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

### 에러 처리 흐름도

**에러 발생 시 처리 과정**:

```
1. 에러 감지 (BIT, ACK, FORMAT, STUFF, CRC)
         ↓
2. Error Counter 증가
   - 송신 에러: TEC += 8
   - 수신 에러: REC += 1
         ↓
3. Error Frame 전송
   - Error Active: Active Error Flag (6 Dominant)
   - Error Passive: Passive Error Flag (6 Recessive)
         ↓
4. 현재 프레임 폐기
         ↓
5. 재전송 대기
   - Error Active: 즉시 재전송 시도
   - Error Passive: 8 bit time 대기 후 재전송
         ↓
6. 상태 확인
   - TEC/REC ≤ 127: Error Active 유지
   - TEC/REC > 127: Error Passive 전환
   - TEC > 255: Bus-Off 전환
```

### 실제 예시: 접촉 불량으로 인한 Bus-Off

**시나리오**: ECU의 CAN 커넥터가 접촉 불량이다.

```
Time 0ms:   전송 시도 → ACK 에러 → TEC = 8
Time 10ms:  전송 시도 → ACK 에러 → TEC = 16
Time 20ms:  전송 시도 → ACK 에러 → TEC = 24
...
Time 150ms: 전송 시도 → ACK 에러 → TEC = 128 → Error Passive [경고]
Time 160ms: 전송 시도 → ACK 에러 → TEC = 136
...
Time 400ms: 전송 시도 → ACK 에러 → TEC = 256 → Bus-Off [차단]

결과: 해당 ECU는 CAN 네트워크에서 완전히 차단됨
```

### 에러 관리 전략

#### 소프트웨어적 대응

```c
/* 에러 상태 모니터링 */
void CAN_ErrorMonitoring(void)
{
    uint8_t tec = CAN_GetTEC();  // Transmit Error Counter
    uint8_t rec = CAN_GetREC();  // Receive Error Counter
    CAN_ErrorState_t state = CAN_GetErrorState();
    
    if (state == ERROR_PASSIVE)
    {
        /* 경고: 통신 품질 저하 */
        LogWarning("CAN Error Passive: TEC=%d, REC=%d", tec, rec);
        
        /* 재전송 간격 증가 */
        SetRetryInterval(RETRY_SLOW);
    }
    else if (state == BUS_OFF)
    {
        /* 치명적: 네트워크 차단 */
        LogError("CAN Bus-Off: TEC=%d", tec);
        
        /* 복구 시도 */
        CAN_Reset();  // Hardware reset
        
        /* 진단 코드 저장 */
        SetDTC(DTC_CAN_BUS_OFF);
        
        /* 운전자에게 알림 */
        DisplayWarning("CAN Communication Error");
    }
}
```

#### 하드웨어적 대응

**예방 조치**:
- 커넥터 품질 확보 (방수, 진동 저항)
- 배선 차폐 (EMI 방지)
- 적절한 종단 저항 설치 (120Ω)
- Transceiver 보호 회로 (ESD protection)

**복구 메커니즘**:
- Watchdog timer로 주기적 상태 확인
- Bus-Off 감지 시 자동 리셋
- 재발 시 Limp-Home 모드 진입

### 에러 통계 및 진단

**에러 발생 빈도 모니터링**:

```c
/* 에러 통계 수집 */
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
            /* ACK 에러는 배선 문제 가능성 높음 */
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
            /* CRC 에러는 노이즈 가능성 높음 */
            break;
    }
}
```

---

## CAN Database (DBC Files)

### DBC 파일이란?

앞서 설명한 CAN 프레임 구조, Arbitration, 에러 처리 등은 모두 **"어떻게 데이터를 전송할 것인가"** (물리/데이터 링크 계층)에 관한 이야기였다.

DBC 파일은 그와 다른 질문에 답한다.

> **"버스에 흘러다니는 저 0과 1들이 대체 무슨 의미인가?"**

DBC(Data Base CAN)는 Vector Informatik사가 만든 텍스트 기반 표준 포맷으로, CAN 버스의 **Raw 바이트(0x00~0xFF)를 사람이 읽을 수 있는 물리값(rpm, km/h, degC)으로 변환하는 암호 해독집**이자 **통신 사양서(Communication Spec)**이다.

```
CAN 버스에서 수신한 Raw 데이터:
ID: 0x200, Data: [0A 28 50 FF 00 00 00 00]

DBC 파일 없이:  "0x0A 0x28 0x50... 이게 뭐지?"

DBC 파일 있음:  EngineSpeed = 2600 rpm
                WaterTemp   = 40 degC
```

---

### 1. DBC 파일 전체 구조

DBC 파일은 위에서 아래로 **순서가 정해진 섹션**으로 구성된다.

```
vehicle.dbc 파일 구조:

VERSION ""                    ← 버전 정보 (보통 비워둠)

NS_ :                         ← Namespace (사용할 키워드 목록)
    NS_DESC_
    CM_
    BA_DEF_
    BA_
    VAL_
    CAT_DEF_
    CAT_
    FILTER
    BA_DEF_DEF_
    EV_DATA_
    ENVVAR_DATA_
    SGTYPE_
    SGTYPE_VAL_
    BA_DEF_SGTYPE_
    BA_SGTYPE_
    SIG_TYPE_REF_
    VAL_TABLE_
    SIG_GROUP_
    SIG_VALTYPE_
    SIGTYPE_VALTYPE_
    BO_TX_BU_
    BA_DEF_REL_
    BA_REL_
    BA_DEF_DEF_REL_
    BU_SG_REL_
    BU_EV_REL_
    BU_BO_REL_
    SDO_
    ENVVAR_DATA_

BS_:                          ← Bus Speed (통신 속도, 예: 500 kbps)

BU_: ECU_Engine ECU_Brake ECU_Cluster ECU_ADAS   ← 네트워크 노드 목록

BO_ 512 EngineData: 8 ECU_Engine                 ← 메시지 정의
 SG_ EngineSpeed : 0|16@1+ (0.25,0) [0|16383.75] "rpm" ECU_Cluster

CM_ SG_ 512 EngineSpeed "엔진 회전수";            ← 주석

BA_DEF_ BO_ "GenMsgCycleTime" INT 0 10000;        ← 속성 정의
BA_ "GenMsgCycleTime" BO_ 512 10;                 ← 속성 값

VAL_ 512 GearStatus 0 "Park" 1 "Reverse" 3 "Drive"; ← 값 테이블
```

**계층 구조**:

```
Network
└── Node (BU_): 네트워크에 연결된 ECU들
    └── Message (BO_): ECU가 전송하는 CAN 프레임 (ID 단위)
        ├── Signal (SG_): 프레임 내 개별 데이터 (RPM, 속도 등)
        └── Attributes (BA_): 메시지/신호의 부가 속성 (주기, 전송 타입)
```

---

### 2. 메시지 정의: BO_

```
형식:
BO_ [MessageID] [MessageName]: [DLC] [Transmitter]

예시:
BO_ 512 EngineData: 8 ECU_Engine
 SG_ EngineSpeed : 0|16@1+ (0.25,0) [0|16383.75] "rpm" ECU_Cluster
 SG_ WaterTemp   : 16|8@1+ (1,-40)  [-40|215]    "degC" ECU_Cluster
```

| 필드 | 예시 값 | 설명 |
|------|--------|------|
| `BO_` | - | 키워드 (독일어 Botschaft = Message) |
| `MessageID` | `512` | CAN ID (십진수). **Standard ID는 그대로, Extended ID는 +0x80000000** |
| `MessageName` | `EngineData` | 메시지 이름 (공백 불가) |
| `DLC` | `8` | 데이터 길이 (0~8 bytes) |
| `Transmitter` | `ECU_Engine` | 이 메시지를 송신하는 노드 이름 |

**Extended CAN ID 표기**:

```
Standard ID (11bit):
BO_ 512 EngineData: 8 ECU_Engine
    ↑ 512 = 0x200 (그대로 기재)

Extended ID (29bit):
BO_ 2147484160 EngineDataExt: 8 ECU_Engine
    ↑ 2147484160 = 0x80000200 = 0x80000000 + 0x200

규칙:
Extended ID = 실제 CAN ID + 0x80000000 (2147483648)

파싱 코드:
if msg_id & 0x80000000:
    can_id = msg_id & 0x1FFFFFFF   # 29bit ID 추출
    is_extended = True
else:
    can_id = msg_id                # 11bit ID 그대로
    is_extended = False
```

---

### 3. 신호 정의: SG_

8바이트(64비트)라는 공간을 어떻게 쪼개서 쓸지 정의한다.

```
형식:
SG_ [SignalName] : [StartBit]|[Length]@[ByteOrder][Signedness] ([Factor],[Offset]) [Min|Max] "[Unit]" [Receiver]

예시:
SG_ EngineSpeed : 0|16@1+ (0.25,0) [0|16383.75] "rpm" ECU_Cluster
     │             │   │   │ │      │      │       │     │
     │             │   │   │ │      │      │       │     └── 수신 노드
     │             │   │   │ │      │      │       └── 단위
     │             │   │   │ │      │      └── 물리값 유효 범위
     │             │   │   │ │      └── (Factor, Offset)
     │             │   │   │ └── 부호 (+/-)
     │             │   │   └── Byte Order (@1/@0)
     │             │   └── 비트 길이
     │             └── 시작 비트
     └── 신호 이름
```

#### ① StartBit (시작 비트)

**Intel과 Motorola의 비트 번호 배치가 다르다.** 이것이 가장 혼동하기 쉬운 부분이다.

```
8바이트 프레임의 비트 번호 배치:

         Byte 0          Byte 1          Byte 2       ...
Intel:  [7][6][5][4][3][2][1][0] [15][14][13][12][11][10][9][8] [23]...
         ↑ MSB방향                ↑ LSB=0에서 연속적으로 증가

Motorola:[7][6][5][4][3][2][1][0] [15][14][13][12][11][10][9][8] [23]...
          ↑ 비트 번호 배치는 동일

차이는 StartBit의 의미:
- Intel   (@1): StartBit = LSB 위치
- Motorola(@0): StartBit = MSB 위치
```

**Intel (Little Endian, @1) 시각화**:

```
SG_ EngineSpeed : 0|16@1+   ← StartBit=0 (LSB 위치), 16비트

         Byte 0                    Byte 1
  [ 7][ 6][ 5][ 4][ 3][ 2][ 1][ 0] [15][14][13][12][11][10][ 9][ 8]
                                  ↑                               ↑
                                LSB(bit0)                      MSB(bit15)

메모리 순서: Byte0 = 하위 바이트, Byte1 = 상위 바이트
수신 데이터: [0x28][0x0A] → Little Endian → 0x0A28 = 2600
```

**Motorola (Big Endian, @0) 시각화**:

```
SG_ EngineSpeed : 7|16@0+   ← StartBit=7 (MSB 위치), 16비트

         Byte 0                    Byte 1
  [ 7][ 6][ 5][ 4][ 3][ 2][ 1][ 0] [15][14][13][12][11][10][ 9][ 8]
    ↑                                                           ↑
  MSB(bit7)                                                  LSB(bit8)

메모리 순서: Byte0 = 상위 바이트, Byte1 = 하위 바이트
수신 데이터: [0x0A][0x28] → Big Endian → 0x0A28 = 2600
```

**현업 주의사항**:

| 방식 | 표기 | 주로 사용 | 파싱 |
|------|------|---------|------|
| Intel | `@1` | ARM MCU, PC (대부분) | StartBit = LSB 위치 |
| Motorola | `@0` | 전통 차량 통신 표준, PowerPC | StartBit = MSB 위치 |

동일한 StartBit=0이라도 Endianness에 따라 전혀 다른 바이트를 읽게 된다. **한 DBC 파일 안에 두 방식이 섞여서 존재**할 수 있으므로 신호마다 확인이 필수다.

#### ② Length (비트 길이)

```
SG_ EngineSpeed : 0|16@1+
                     ↑ 16비트 = 2바이트 사용

일반적인 신호 크기:
- 1 bit:  Boolean (ON/OFF, 열림/닫힘)
- 4 bit:  작은 정수 (기어 단수: 0~15)
- 8 bit:  온도, 압력 등 (0~255)
- 16 bit: RPM, 속도 등 (0~65535)
- 32 bit: 타임스탬프, 누적 주행거리
```

#### ③ Byte Order & Signedness

```
Byte Order:
  @1 → Intel (Little Endian)
  @0 → Motorola (Big Endian)

Signedness:
  + → Unsigned (부호 없음: 0 ~ 양수만)
  - → Signed   (부호 있음: 음수 표현 가능, 2의 보수)

조합:
  @1+  Intel  Unsigned  (가장 흔한 경우)
  @1-  Intel  Signed
  @0+  Motorola Unsigned
  @0-  Motorola Signed
```

#### ④ Factor & Offset (물리값 변환)

```
공식:
Physical_Value = (Raw_Value × Factor) + Offset

예시 분석:
SG_ EngineSpeed : 0|16@1+ (0.25, 0) [0|16383.75] "rpm"
                            │      │
                          Factor  Offset

CAN 버스에서 0x0064 (= 100) 수신:
Physical = 100 × 0.25 + 0 = 25.0 rpm

SG_ WaterTemp : 16|8@1+ (1, -40) [-40|215] "degC"
                          │    │
                        Factor Offset

CAN 버스에서 0x50 (= 80) 수신:
Physical = 80 × 1 + (-40) = 40 degC
```

**왜 Factor와 Offset이 필요한가?**

```
이유 1: 소수점 표현
- CAN은 정수만 전송 가능 (Raw = 정수)
- Factor = 0.25이면 0.25 단위로 값 표현 가능
- 예: Raw 100 → 25.0 rpm (소수점 표현)

이유 2: 음수 표현 (Offset 활용)
- Raw는 항상 0 이상의 정수
- Offset = -40이면 실제 값 범위를 -40~215로 이동
- 예: Raw 0 → -40 degC (음수 표현)

이유 3: 해상도 vs 범위 트레이드오프
- 16bit = 0~65535 범위
- Factor = 0.1이면 → 0.0~6553.5 (소수점 1자리, 좁은 범위)
- Factor = 1이면  → 0~65535 (정수, 넓은 범위)
- 필요한 해상도와 범위에 맞게 Factor 선택
```

#### ⑤ Min | Max (유효 범위)

```
SG_ EngineSpeed : 0|16@1+ (0.25,0) [0|16383.75] "rpm"
                                     ↑      ↑
                                    Min    Max

주의:
- Min/Max는 물리값 기준 (Factor/Offset 적용 후)
- 엔진 RPM의 Raw 범위: 0~65535
- Factor=0.25이면 물리값: 0~16383.75 rpm
- 엔진이 16383 rpm은 불가능하지만 이론적 최대값

실제 유효 범위는 별도로 문서화 필요
(예: 공회전 750rpm ~ 레드라인 8000rpm)
```

#### ⑥ Receiver (수신 노드)

```
SG_ EngineSpeed : 0|16@1+ (0.25,0) [0|16383.75] "rpm" ECU_Cluster,ECU_ADAS

수신 노드가 여러 개이면 쉼표로 구분

Vector__XXX:
- Vector Informatik 툴에서 사용하는 특수 값
- "수신 노드 미지정" 또는 "모든 노드가 수신 가능"을 의미
```

---

### 4. 값 테이블: VAL_

신호가 연속적인 값(RPM, 속도)이 아니라 **이산적인 상태(State)**를 나타낼 때 사용한다. C언어의 `enum`과 동일한 개념이다.

```
형식:
VAL_ [MessageID] [SignalName] [Value] "Description" [Value] "Description" ... ;

예시:
VAL_ 512 GearStatus 0 "Park" 1 "Reverse" 2 "Neutral" 3 "Drive" ;

Raw 값 → 의미:
  0 → "Park"    (P단)
  1 → "Reverse" (R단)
  2 → "Neutral" (N단)
  3 → "Drive"   (D단)
```

**VAL_ 사용 예시 (복합)**:

```
VAL_ 768 EngineStatus
  0 "Off"
  1 "Cranking"
  2 "Running"
  3 "Error"
  255 "Invalid" ;

DBC 파싱 도구에서:
Raw: 2 → 자동으로 "Running" 문자열로 변환
→ 코드에서 숫자 대신 의미있는 이름으로 처리 가능
```

---

### 5. 멀티플렉싱 신호: MUX

한 메시지 ID로 **여러 종류의 데이터를 선택적으로 전송**하는 기법이다. 8바이트 제한을 극복하기 위해 사용한다.

```
개념:
특정 비트(Multiplexer)의 값에 따라 같은 위치에 다른 신호가 들어옴

문법:
SG_ MuxSignal M   : ...    ← M:  Multiplexer (모드 선택자)
SG_ Signal_A  m0  : ...    ← m0: MuxSignal=0일 때만 유효
SG_ Signal_B  m1  : ...    ← m1: MuxSignal=1일 때만 유효
SG_ Signal_C  m2  : ...    ← m2: MuxSignal=2일 때만 유효
```

**실제 예시 (진단 데이터)**:

```
BO_ 768 DiagData: 8 ECU_Engine
 SG_ PageSelector M   : 0|4@1+  (1,0)    [0|15]   ""     Vector__XXX
 SG_ TempData     m0  : 8|16@1+ (0.1,0)  [0|200]  "degC" ECU_Diag
 SG_ PressData    m1  : 8|16@1+ (0.01,0) [0|10]   "bar"  ECU_Diag
 SG_ VoltData     m2  : 8|16@1+ (0.01,0) [0|20]   "V"    ECU_Diag

수신 데이터 해석:
PageSelector=0 → Byte 1~2가 TempData  (온도 모드)
PageSelector=1 → Byte 1~2가 PressData (압력 모드)
PageSelector=2 → Byte 1~2가 VoltData  (전압 모드)

Raw 데이터 예시:
[00][F0][03][00]... → PageSelector=0, TempData=0x03F0=1008 → 100.8 degC
[01][64][00][00]... → PageSelector=1, PressData=0x0064=100 → 1.00 bar
```

**왜 사용하는가?**

```
없이 구현한다면:
BO_ 769 DiagTemp:  8 ECU_Engine  ← 온도 전용 메시지
BO_ 770 DiagPress: 8 ECU_Engine  ← 압력 전용 메시지
BO_ 771 DiagVolt:  8 ECU_Engine  ← 전압 전용 메시지
→ CAN ID 3개 낭비, 버스 부하 증가

MUX 사용:
BO_ 768 DiagData: 8 ECU_Engine   ← 1개의 ID로 해결
→ CAN ID 절약, 버스 효율 향상
```

---

### 6. 속성 정의: BA_DEF_ / BA_

메시지와 신호에 **추가 메타데이터**를 붙이는 기능이다. 가장 중요한 것은 **전송 주기(Cycle Time)**와 **전송 방식(Send Type)**이다.

```
형식:
BA_DEF_ [적용대상] "[속성명]" [타입] [범위];   ← 속성 정의
BA_ "[속성명]" [적용대상] [ID] [값];             ← 실제 값 지정

예시:
BA_DEF_ BO_ "GenMsgCycleTime" INT 0 10000;
BA_DEF_ BO_ "GenMsgSendType"  ENUM "Cyclic","Event","CyclicEvent","NoMsgSendType";
BA_DEF_ SG_ "SystemSignalLongSymbol" STRING;

BA_ "GenMsgCycleTime" BO_ 512 10;         ← ID 512 메시지: 10ms 주기
BA_ "GenMsgSendType"  BO_ 512 "Cyclic";   ← 주기적 전송 방식
BA_ "GenMsgCycleTime" BO_ 768 0;          ← ID 768 메시지: 이벤트 방식 (주기 없음)
BA_ "GenMsgSendType"  BO_ 768 "Event";    ← 이벤트 발생 시에만 전송
```

**Send Type 종류**:

| Send Type | 설명 | 사용 예 |
|----------|------|--------|
| `Cyclic` | 일정 주기로 반복 전송 | 엔진 RPM (10ms), 차속 (20ms) |
| `Event` | 변화 발생 시에만 전송 | 도어 열림/닫힘, 버튼 누름 |
| `CyclicEvent` | 주기적 전송 + 변화 시 즉시 전송 | 기어 상태 |
| `NoMsgSendType` | 전송 방식 미정의 | 수신 전용 메시지 |

**왜 Cycle Time이 중요한가?**

```
활용 1: IDS (침입 탐지)
- GenMsgCycleTime = 10ms인데, 1ms마다 수신되면 → DoS 공격 의심

활용 2: 버스 부하 계산
Bus Load(%) = Σ (Message Size × Frequency) / Bus Speed × 100
예: 512 메시지 (111bit, 100Hz), 768 메시지 (111bit, 10Hz)
Bus Load = (111×100 + 111×10) / 500,000 × 100 = 2.44%

활용 3: AUTOSAR 스케줄링
- COM 모듈이 BA_를 읽어 PDU 전송 타이밍 자동 설정
- 개발자가 직접 타이머 설정 불필요
```

---

### 7. 주석: CM_

```
형식:
CM_ "[네트워크 주석]";
CM_ BU_ [NodeName] "[주석]";
CM_ BO_ [MessageID] "[주석]";
CM_ SG_ [MessageID] [SignalName] "[주석]";

예시:
CM_ "Vehicle Communication Network - Engine Control";
CM_ BU_ ECU_Engine "엔진 제어 ECU. Bosch EDC17 기반";
CM_ BO_ 512 "엔진 데이터 메시지. 10ms 주기. ISO 15765-4 준수";
CM_ SG_ 512 EngineSpeed "엔진 회전수. 공회전: 750rpm, 레드라인: 8000rpm. 오차 ±5rpm";
CM_ SG_ 512 WaterTemp "냉각수 온도. 정상 범위: 80~95degC. 105degC 초과 시 경고";
```

**주석이 중요한 이유**:

```
현실:
- DBC 파일 하나가 수백 개의 Signal 포함
- 6개월 후 자신이 만든 DBC도 의미 파악 어려움
- OEM(현대/기아/GM 등)은 DBC 납품 시 CM_ 작성 필수 요구

없으면:
SG_ Sig_0x3F2_A : 32|12@1+ (0.5,-100) [-100|1947.5] "" Vector__XXX
→ "이게 뭔 신호야?"

있으면:
CM_ SG_ 1010 Sig_0x3F2_A "전방 레이더 감지 거리. 음수=차량 전방, 양수=차량 후방";
→ 명확한 의미 파악
```

---

### 8. 종합 예시: 전체 DBC 코드와 데이터 흐름

**DBC 파일 (vehicle.dbc)**:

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

BO_ 768 BrakeData: 8 ECU_Brake
 SG_ BrakePressure M   : 0|8@1+  (1,0)    [0|255]  "bar"  ECU_ADAS
 SG_ FrontPressure m0  : 8|16@1+ (0.1,0)  [0|200]  "bar"  ECU_ADAS
 SG_ RearPressure  m1  : 8|16@1+ (0.1,0)  [0|200]  "bar"  ECU_ADAS

CM_ BO_ 512 "엔진 제어 데이터. 10ms 주기 전송";
CM_ SG_ 512 EngineSpeed "엔진 회전수. 공회전 750rpm, 레드라인 8000rpm";
CM_ SG_ 512 WaterTemp "냉각수 온도. 정상 범위 80~95degC";

BA_DEF_ BO_ "GenMsgCycleTime" INT 0 10000;
BA_DEF_ BO_ "GenMsgSendType" ENUM "Cyclic","Event","NoMsgSendType";

BA_ "GenMsgCycleTime" BO_ 512 10;
BA_ "GenMsgSendType"  BO_ 512 "Cyclic";
BA_ "GenMsgCycleTime" BO_ 768 0;
BA_ "GenMsgSendType"  BO_ 768 "Event";

VAL_ 512 GearStatus 0 "Park" 1 "Reverse" 2 "Neutral" 3 "Drive" 15 "Invalid" ;
```

**실제 수신 데이터 해석**:

```
수신 메시지:
ID: 0x200 (=512), Data: [28 0A 50 03 00 00 00 00]

Signal 추출 (Intel @1, LSB 기준):

EngineSpeed (StartBit=0, 16bit, Intel):
  Byte0=0x28, Byte1=0x0A
  Little Endian → 0x0A28 = 2600 (Raw)
  Physical = 2600 × 0.25 + 0 = 650.0 rpm

WaterTemp (StartBit=16, 8bit, Intel):
  Byte2=0x50 = 80 (Raw)
  Physical = 80 × 1 + (-40) = 40.0 degC

ThrottlePos (StartBit=24, 8bit, Intel):
  Byte3=0x03 = 3 (Raw)
  Physical = 3 × 0.4 + 0 = 1.2 %

GearStatus (StartBit=32, 4bit, Intel):
  Byte4 하위 4bit = 0x00 = 0 (Raw)
  VAL_ 조회: 0 → "Park"

최종 결과:
  EngineSpeed = 650.0 rpm
  WaterTemp   = 40.0 degC
  ThrottlePos = 1.2 %
  GearStatus  = "Park"
```

---

### 9. Python cantools로 DBC 파싱

실무에서 가장 많이 사용하는 DBC 파싱 방법이다.

```python
# 설치: pip install cantools

import cantools

# DBC 파일 로드
db = cantools.database.load_file('vehicle.dbc')

# 메시지 정보 확인
msg = db.get_message_by_name('EngineData')
print(f"ID: {msg.frame_id}")        # 512
print(f"DLC: {msg.length}")         # 8
print(f"Cycle: {msg.cycle_time}ms") # 10ms

# 신호 목록 확인
for sig in msg.signals:
    print(f"Signal: {sig.name}")
    print(f"  StartBit={sig.start}, Length={sig.length}")
    print(f"  Factor={sig.scale}, Offset={sig.offset}")
    print(f"  Range=[{sig.minimum}, {sig.maximum}] {sig.unit}")
    print(f"  Endian={'Little' if sig.byte_order == 'little_endian' else 'Big'}")

# Raw CAN 프레임 디코딩 (수신 시)
raw_data = bytes([0x28, 0x0A, 0x50, 0x03, 0x00, 0x00, 0x00, 0x00])
decoded = db.decode_message(512, raw_data)
print(decoded)
# 출력: {'EngineSpeed': 650.0, 'WaterTemp': 40.0, 'ThrottlePos': 1.2, 'GearStatus': 'Park'}

# 물리값 → Raw 인코딩 (송신 시)
encoded = msg.encode({
    'EngineSpeed': 3000.0,
    'WaterTemp': 90.0,
    'ThrottlePos': 50.0,
    'GearStatus': 'Drive'
})
print(encoded.hex())  # → CAN 버스에 전송할 Raw 바이트

# VAL_ 자동 적용: 문자열로 인코딩/디코딩
data = msg.encode({'GearStatus': 'Drive'})   # 'Drive'=3 자동 변환
decoded = db.decode_message(512, data)
print(decoded['GearStatus'])   # 'Drive' 출력

# MUX 신호 디코딩
brake_msg = db.get_message_by_name('BrakeData')
mux_data = bytes([0x00, 0xF0, 0x03, 0,0,0,0,0])  # PageSelector=0
decoded = db.decode_message(768, mux_data)
print(decoded)
# 출력: {'BrakePressure': 0, 'FrontPressure': 101.6}  # RearPressure는 None
```

---

### 10. DBC 관련 개발 도구

| 도구 | 제조사 | 용도 | 비용 |
|------|--------|------|------|
| **CANdb++** | Vector | DBC 생성/편집 전용 IDE | 유료 |
| **CANoe** | Vector | DBC 기반 시뮬레이션/테스트 | 유료 |
| **CANalyzer** | Vector | CAN 버스 분석 + DBC 적용 | 유료 |
| **PCAN-View** | Peak System | 무료 CAN 모니터링, DBC 로드 | 무료 |
| **cantools** | Python | DBC 파싱, 인코딩/디코딩 | 오픈소스 |
| **python-can** | Python | CAN 하드웨어 제어 + cantools 연동 | 오픈소스 |
| **SavvyCAN** | - | 오픈소스 GUI CAN 분석기 | 오픈소스 |

**python-can + cantools 연동 (실시간 수신)**:

```python
import can
import cantools

db = cantools.database.load_file('vehicle.dbc')
bus = can.interface.Bus(channel='can0', bustype='socketcan')

print("CAN 수신 대기...")
for msg in bus:
    try:
        decoded = db.decode_message(msg.arbitration_id, msg.data)
        msg_name = db.get_message_by_frame_id(msg.arbitration_id).name
        print(f"[{msg.timestamp:.3f}] {msg_name}: {decoded}")
    except Exception:
        pass  # DBC에 없는 메시지 무시
```

---

## CAN Bit Timing

### Bit Timing이란?

CAN 통신에서 하나의 비트(1 Bit)는 단순히 High/Low 상태 하나로 끝나는 것이 아니다. 내부적으로 **4가지 세그먼트(Segment)**로 나뉘며, 이 세그먼트들의 합이 **1 Bit의 전송 시간(Nominal Bit Time)**이 된다.

이 시간의 최소 단위는 **Tq (Time Quantum)**이라 부르며, 각 세그먼트는 여러 개의 Tq로 구성된다.

```
Nominal Bit Time = Sync_Seg + Prop_Seg + Phase_Seg1 + Phase_Seg2
```

**왜 이것을 알아야 하는가?**

임베디드 개발 시 `BaudRate = 500kbps`라고만 설정한다고 끝나는 것이 아니다. 잘못된 Bit Timing 설정은 다음과 같은 증상으로 나타난다:

- 가까운 거리에서는 통신이 잘 되는데, **선이 길어지면 통신이 끊기는 현상**
- 특정 온도(고온/저온)에서만 통신 오류 발생 (클럭 드리프트 문제)
- 특정 노드와만 통신 실패 (Oscillator Tolerance 미충족)

---

### 1. Time Quantum (Tq)

Tq는 CAN 컨트롤러의 모든 시간 설정의 기본 단위이다.

**Tq 계산 공식**:

```
Tq = Prescaler / f_clk

예시:
MCU 클럭(f_clk) = 80 MHz, Prescaler = 4
Tq = 4 / 80,000,000 = 50 ns
```

**Prescaler의 역할**:

```
f_clk = 80 MHz (클럭 주기 = 12.5 ns)

Prescaler = 1 → Tq = 12.5 ns  (매우 세밀한 조정 가능, 고속 통신용)
Prescaler = 4 → Tq = 50 ns    (일반적인 CAN 500 kbps 설정)
Prescaler = 8 → Tq = 100 ns   (느린 통신, 긴 케이블)

Prescaler가 클수록:
- Tq가 길어짐 → 세그먼트 당 절대 시간 증가 → 긴 케이블 대응 가능
- 하지만 Bit Time 조정의 세밀함이 떨어짐
```

---

### 2. 4가지 세그먼트 상세

```
1 Bit Time:
┌──────────┬────────────────┬───────────────┬───────────────┐
│ Sync_Seg │   Prop_Seg     │  Phase_Seg1   │  Phase_Seg2   │
│  1 Tq    │  1 ~ 8 Tq     │  1 ~ 8 Tq    │  ~ Tq        │
└──────────┴────────────────┴───────────────┴───────────────┘
                                            ↑
                                       Sample Point
```

#### ① Sync_Seg (Synchronization Segment)

| 항목 | 내용 |
|------|------|
| **길이** | 고정 **1 Tq** (변경 불가) |
| **역할** | 비트의 시작을 알리는 동기화 구간 |
| **원리** | 버스 상에서 신호의 변동(Edge: Recessive → Dominant)이 이 구간 내에서 발생해야 "동기화가 맞았다"고 판단 |

```
정상 동기화:
         Sync_Seg
         ┌──────┐
버스: ────┤ Edge │──────────────────────
         └──────┘
           ↑ 이 안에 Edge가 있어야 함

동기화 어긋남:
                   Sync_Seg
                   ┌──────┐
버스: ─────────────┤ Edge │────────────
                   └──────┘
                     ↑ 예상보다 늦게 도착 → Resynchronization 필요
```

#### ② Prop_Seg (Propagation Segment)

| 항목 | 내용 |
|------|------|
| **길이** | 1 ~ 8 Tq (설정 가능) |
| **역할** | 물리적 신호 전파 지연을 보상 |

**왜 필요한가?**

CAN의 Bitwise Arbitration 메커니즘 때문이다. 내가 보낸 신호가 버스 끝까지 전파되어 돌아올 때까지 기다려야 충돌 여부를 판단할 수 있다.

```
신호 전파 경로:
ECU A (송신) → CAN Bus (40m) → ECU Z (수신) → 반사 → ECU A (수신)

전파 지연 계산:
- 전기 신호 속도: 약 빛의 2/3 속도 ≈ 200,000 km/s = 200 m/μs
- 40m 케이블 왕복: 40 × 2 / 200,000,000 = 400 ns
- Transceiver 지연: 약 100 ~ 200 ns (Tx + Rx)
- 총 지연: 약 600 ns

→ Prop_Seg ≥ 총 지연 시간 설정 필요
→ Tq = 50 ns이면, Prop_Seg ≥ 600 ns / 50 ns = 12 Tq
→ 하지만 최대 8 Tq → Tq를 늘려야 함 (Prescaler 조정)
```

**케이블 길이와 최대 Baud Rate의 관계**:

| 케이블 길이 | 전파 지연 | 최대 Baud Rate | 비고 |
|-----------|---------|-------------|------|
| 1 m | 약 10 ns | 1 Mbps | 최대 속도 |
| 10 m | 약 100 ns | 500 kbps | 일반 차량 내부 |
| 40 m | 약 400 ns | 250 kbps | 대형 차량 (트럭) |
| 100 m | 약 1 μs | 125 kbps | 공장 자동화 |
| 500 m | 약 5 μs | 50 kbps | 산업용 CAN |

#### ③ Phase_Seg1 (Phase Buffer Segment 1)

| 항목 | 내용 |
|------|------|
| **길이** | 1 ~ 8 Tq (설정 가능) |
| **역할** | Sample Point 이전 버퍼 |
| **기능** | 비트가 예상보다 **늦게** 들어올 때, 이 구간을 **늘려서(Lengthening)** 샘플링 타이밍을 뒤로 미룸 |

```
정상:       [Sync][Prop][Phase1][Phase2]
                                ↑ Sample Point

비트 늦게 도착: [Sync][Prop][Phase1 + ΔTq][Phase2]
                                         ↑ Sample Point (뒤로 이동)
```

#### ④ Phase_Seg2 (Phase Buffer Segment 2)

| 항목 | 내용 |
|------|------|
| **길이** | Max(Phase_Seg1, IPT) 이상 |
| **역할** | Sample Point 이후 버퍼 |
| **기능** | 비트가 예상보다 **빨리** 들어올 때, 이 구간을 **줄여서(Shortening)** 다음 비트 시작을 앞당김 |

```
정상:        [Sync][Prop][Phase1][Phase2]
                                 ↑ Sample Point

비트 빨리 도착: [Sync][Prop][Phase1][Phase2 - ΔTq]
                              ↑ Sample Point (앞으로 이동)
```

**IPT (Information Processing Time) 제약**:

```
IPT:
- CAN 컨트롤러가 Sample Point에서 비트를 읽은 후
  내부적으로 처리(비교, 판정, 기록)하는 데 걸리는 시간
- 보통 0 ~ 2 Tq (컨트롤러 제조사마다 다름)

제약 조건:
Phase_Seg2 ≥ IPT

왜?
Phase_Seg2 < IPT 이면:
  샘플링 직후 이미 다음 비트가 시작됨
  → 컨트롤러가 처리할 시간이 없어짐
  → 비트 판정 오류 발생

STM32 M_CAN 컨트롤러: IPT = 2 Tq
→ Phase_Seg2 ≥ 2 Tq 설정 필수
```

---

### 3. 핵심 파라미터

#### Sample Point (샘플 포인트)

**정의**: 실제로 "이 비트가 0인지 1인지"를 판독하는 시점

**위치**: Phase_Seg1과 Phase_Seg2 경계

**계산식**:

```
Sample Point (%) = (Sync_Seg + Prop_Seg + Phase_Seg1) / Total Bit Time × 100
```

**권장값**:

| 용도 | Sample Point | 이유 |
|------|-------------|------|
| **CiA 표준 권장** | **87.5%** | 가장 보편적인 설정 |
| 일반적인 범위 | 75% ~ 87.5% | 대부분의 환경에서 안정적 |
| 짧은 케이블 (< 1m) | 70% ~ 80% | Prop_Seg가 짧아도 됨 |
| 긴 케이블 (> 10m) | 85% ~ 87.5% | Prop_Seg를 충분히 확보 |

**왜 뒤쪽에 위치하는가?**

```
신호 전파 관점:
────────────────────────────────────────────────────────
│  Sync  │          Prop          │  Phase1  │ Phase2  │
────────────────────────────────────────────────────────
  ← 신호 안정화 대기 시간 →          ↑
                                Sample Point

- 긴 케이블일수록 신호가 안정화되는 데 시간이 걸림
- Sample Point를 최대한 뒤로 미룰수록 안정된 신호 판독 가능
- 너무 뒤로 가면 Phase_Seg2가 짧아져 IPT 조건 미충족 위험
```

#### SJW (Synchronization Jump Width)

**정의**: 재동기화(Resynchronization) 시 한 번에 조정할 수 있는 최대 Tq 수

**범위**: 1 ~ 4 Tq (규격 상한), 1 ~ min(4, Phase_Seg2) 권장

**동작**:

```
클럭 오차로 비트가 늦게 도착:
→ Phase_Seg1을 SJW Tq만큼 늘림 (Lengthening)
→ Sample Point가 뒤로 이동

클럭 오차로 비트가 빨리 도착:
→ Phase_Seg2를 SJW Tq만큼 줄임 (Shortening)
→ 다음 비트 시작이 앞당겨짐
```

**Oscillator Tolerance와의 관계**:

```
CAN 규격 (ISO 11898-1) 클럭 허용 오차:
- Classic CAN:          ±0.5% 이내 권장
- CAN-FD Nominal:       ±0.5%
- CAN-FD Data Phase:    ±0.1% 이내 (엄격!)

SJW 최소값 계산:
SJW ≥ 클럭 오차율 × Total Bit Time (Tq 단위)

예시:
클럭 오차 0.5%, Total Bit Time = 20 Tq
SJW ≥ 0.005 × 20 = 0.1 → 최소 1 Tq

저가 크리스탈 사용 (오차 ±1%):
SJW ≥ 0.01 × 20 = 0.2 → 최소 1 Tq (여유를 위해 2~3 Tq 설정 권장)
```

**SJW 설정의 트레이드오프**:

| SJW 값 | 장점 | 단점 |
|--------|------|------|
| 너무 작음 (1 Tq) | 노이즈에 강함 | 클럭 오차 대응 불가, 통신 에러 |
| 너무 큼 (4 Tq) | 클럭 오차 대응 폭 넓음 | 노이즈에 취약, 잘못된 Edge에 동기화 |
| 적당한 값 (1~3 Tq) | 균형 잡힌 설정 | 케이블 환경에 따라 조정 필요 |

---

### 4. Hard Synchronization vs. Resynchronization

동기화에는 두 가지 방식이 있으며, 상황에 따라 다르게 동작한다.

#### Hard Synchronization (강제 동기화)

```
발생 시점:
  버스 Idle 상태 → SOF 비트의 Dominant Edge 감지 시

동작:
  비트 카운터를 즉시 리셋
  현재 감지된 Edge를 Sync_Seg의 시작으로 간주

특징:
  - 프레임 전송 시작 시 단 한 번만 발생
  - Phase_Seg1, Phase_Seg2의 크기에 관계없이 완전 리셋
  - SJW 제한을 받지 않음

시각화:
버스:  ─────────────┐    ← Idle → SOF Dominant Edge
                    │
카운터: 즉시 리셋!   └─[Sync][Prop][Phase1][Phase2]...
```

#### Resynchronization (재동기화)

```
발생 시점:
  전송 중 Edge가 Sync_Seg 밖에서 감지될 때
  (클럭 드리프트, 전파 지연으로 인해 발생)

동작 1: Edge가 늦게 도착 (Positive Phase Error)
  Phase_Seg1을 SJW Tq만큼 늘림
  → Sample Point가 뒤로 이동

동작 2: Edge가 빨리 도착 (Negative Phase Error)
  Phase_Seg2를 SJW Tq만큼 줄임
  → 다음 Sync_Seg가 앞당겨짐

특징:
  - 프레임 전송 내내 반복 발생 가능
  - 조정 폭은 SJW 이내로 제한
  - 급격한 변화 방지 (버스 안정성 유지)

시각화 (Edge 늦게 도착):
예상:  [Sync][Prop][Phase1    ][Phase2]
                         ↑ Sample Point 예상 위치

실제:  [Sync][Prop][Phase1 + ΔTq][Phase2]
                              ↑ Sample Point (뒤로 이동, ΔTq ≤ SJW)
```

**두 방식의 비교**:

| 구분 | Hard Synchronization | Resynchronization |
|------|---------------------|------------------|
| **발생 시점** | 프레임 시작(SOF) | 전송 중 (반복) |
| **조정 폭** | 제한 없음 (완전 리셋) | SJW 이내 |
| **발생 조건** | 버스 Idle → Dominant Edge | Sync_Seg 밖에서 Edge 감지 |
| **목적** | 프레임 시작 동기화 | 클럭 드리프트 보상 |

---

### 5. 세그먼트 제약 조건 (규격 준수)

세그먼트 값을 자유롭게 설정할 수 있는 것처럼 보이지만, **CAN 규격(ISO 11898-1)상 반드시 지켜야 할 제약**이 있다.

```
필수 제약 조건:

① Sync_Seg = 1 Tq (고정, 절대 변경 불가)

② Prop_Seg + Phase_Seg1 ≥ Phase_Seg2
   (샘플 포인트 이전이 이후보다 길어야 함)

③ Phase_Seg2 ≥ SJW
   (SJW로 Phase_Seg2를 줄일 수 있어야 하므로)

④ Phase_Seg2 ≥ IPT
   (컨트롤러 내부 처리 시간 보장)

⑤ Total Bit Time ≥ 8 Tq (최소값)
   (너무 짧으면 동기화 자체가 불가능)

⑥ SJW ≤ min(4, Phase_Seg1, Phase_Seg2)
   (SJW가 세그먼트보다 클 수 없음)
```

**제약 위반 시 발생하는 문제**:

```
② 위반 (Prop+Phase1 < Phase2):
   Sample Point가 Bit Time의 50% 미만
   → 신호가 안정화되기 전에 샘플링
   → 노이즈에 취약, 에러 급증

③ 위반 (Phase2 < SJW):
   SJW로 Phase_Seg2를 줄이다가 Phase_Seg2가 음수가 됨
   → 컨트롤러 오동작 (undefined behavior)

④ 위반 (Phase2 < IPT):
   샘플링 직후 다음 비트가 시작됨
   → 비트 판정 오류
```

---

### 6. 실제 Baud Rate 계산 예제

**목표**: 500 kbps 달성, Sample Point 87.5%, MCU 클럭 80 MHz

**Step 1: 목표 Bit Time 계산**

```
Bit Time = 1 / 500,000 = 2,000 ns
```

**Step 2: Tq 결정**

```
Total Bit Time을 Tq 개수로 표현:
- 많은 Tq → 세밀한 세그먼트 조정 가능
- CiA 권장: 8 ~ 25 Tq

16 Tq로 설정:
Tq = 2,000 ns / 16 = 125 ns

Prescaler = Tq × f_clk = 125 ns × 80 MHz = 10
```

**Step 3: 세그먼트 분배 (Sample Point 87.5%)**

```
Sample Point 87.5% = 14/16 위치

Sync_Seg  = 1 Tq   (고정)
Prop_Seg  = 7 Tq   ← 설정값
Phase_Seg1 = 6 Tq  ← 설정값
─────────────────
Sample Point 위치: 1 + 7 + 6 = 14 Tq = 87.5%

Phase_Seg2 = 2 Tq  (16 - 14 = 2)

검증:
- Sample Point = 14/16 × 100 = 87.5% ✓
- Prop+Phase1 (13) ≥ Phase2 (2) ✓
- Phase2 (2) ≥ SJW (설정: 1) ✓
- Phase2 (2) ≥ IPT (STM32: 2) ✓ (딱 맞음)

결과:
Prescaler = 10, Sync=1, Prop=7, Phase1=6, Phase2=2, SJW=1
→ Baud Rate = 80 MHz / (10 × 16) = 500,000 bps = 500 kbps ✓
```

**Step 4: STM32 HAL 코드 적용**

```c
FDCAN_HandleTypeDef hfdcan1;

void CAN_Init_500kbps(void) {
    hfdcan1.Instance = FDCAN1;

    /* Nominal (Classic CAN 또는 CAN-FD Arbitration Phase) */
    hfdcan1.Init.NominalPrescaler    = 10;  // Tq = 125 ns
    hfdcan1.Init.NominalSyncJumpWidth = 1;  // SJW = 1 Tq
    hfdcan1.Init.NominalTimeSeg1     = 13;  // Prop(7) + Phase1(6) = 13 Tq
    hfdcan1.Init.NominalTimeSeg2     =  2;  // Phase2 = 2 Tq
    // Bit Time = 1 + 13 + 2 = 16 Tq → 500 kbps @ 80 MHz ✓
    // Sample Point = (1 + 13) / 16 = 87.5% ✓

    hfdcan1.Init.FrameFormat = FDCAN_FRAME_CLASSIC;
    hfdcan1.Init.Mode        = FDCAN_MODE_NORMAL;

    HAL_FDCAN_Init(&hfdcan1);
    HAL_FDCAN_Start(&hfdcan1);
}
```

---

### 7. CAN-FD의 Dual Bit Timing

CAN-FD는 Arbitration Phase와 Data Phase의 속도가 다르기 때문에, **Bit Timing 설정이 2세트 필요**하다.

```
CAN-FD 컨트롤러의 Bit Timing 레지스터:

Nominal (Arbitration Phase): 500 kbps
┌──────────┬────────────────┬───────────────┬───────────────┐
│ Sync_Seg │   Prop_Seg     │  Phase_Seg1   │  Phase_Seg2   │
│  1 Tq    │   7 Tq         │   6 Tq        │   2 Tq        │
└──────────┴────────────────┴───────────────┴───────────────┘
Prescaler = 10, f_clk = 80 MHz → Tq = 125 ns → 500 kbps

Data (Data Phase): 2 Mbps
┌──────────┬───────────┬───────────┬───────────┐
│ Sync_Seg │ Prop_Seg  │ Phase_Seg1│ Phase_Seg2│
│  1 Tq    │  3 Tq     │  2 Tq     │  2 Tq     │
└──────────┴───────────┴───────────┴───────────┘
Prescaler = 2, f_clk = 80 MHz → Tq = 25 ns → 2 Mbps
(1 + 3 + 2 + 2 = 8 Tq, 25 ns × 8 = 200 ns → 5 Mbps??)
```

**Data Phase Bit Timing 계산 (2 Mbps)**:

```
목표: 2 Mbps
Bit Time = 1 / 2,000,000 = 500 ns

Tq 개수: 10 Tq (Sample Point: 80%)
Tq = 500 ns / 10 = 50 ns
Prescaler = 50 ns × 80 MHz = 4

세그먼트:
Sync_Seg   = 1 Tq
Prop_Seg   = 4 Tq
Phase_Seg1 = 3 Tq  → Sample Point = (1+4+3)/10 = 80%
Phase_Seg2 = 2 Tq

STM32 HAL (CAN-FD):
hfdcan1.Init.DataPrescaler    =  4;
hfdcan1.Init.DataSyncJumpWidth =  2;
hfdcan1.Init.DataTimeSeg1     =  7;  // Prop(4) + Phase1(3) = 7 Tq
hfdcan1.Init.DataTimeSeg2     =  2;  // Phase2 = 2 Tq
// 2 Mbps @ 80 MHz ✓

주의: Data Phase에서는 TDC(Transmitter Delay Compensation) 필수!
      (CAN-FD 섹션 참고)
```

**왜 Data Phase의 Sample Point는 더 앞쪽인가?**

```
Nominal (500 kbps): Sample Point 87.5%
Data (2 Mbps):      Sample Point 75~80%

이유:
- Data Phase에서는 TDC가 Transmitter Delay를 보상
- 별도의 Secondary Sample Point(SSP)를 사용
- Prop_Seg를 길게 잡을 필요가 없음 (TDC가 대신 처리)
- 따라서 Sample Point를 앞으로 당겨도 안전
```

---

### 8. CAN Bit Timing 설정 가이드

**상황별 권장 설정**:

| 상황 | Prop_Seg | Phase_Seg1 | Phase_Seg2 | SJW | Sample Point |
|------|---------|-----------|-----------|-----|-------------|
| 짧은 케이블 (< 1m), 정밀 클럭 | 1~3 Tq | 3~5 Tq | 2~3 Tq | 1 Tq | 75~80% |
| **일반 차량 (1~10m)** | **5~8 Tq** | **4~6 Tq** | **2~4 Tq** | **1~2 Tq** | **87.5%** |
| 긴 케이블 (10~40m) | 6~8 Tq | 5~7 Tq | 3~4 Tq | 2~3 Tq | 85~87.5% |
| 저가 크리스탈 (고오차) | 5~7 Tq | 5~7 Tq | 4~5 Tq | 3~4 Tq | 80~85% |

**일반적인 CAN Baud Rate 설정표** (f_clk = 80 MHz 기준):

| Baud Rate | Prescaler | Tq | Prop+Phase1 | Phase2 | SJW | Sample Point |
|----------|---------|-----|------------|--------|-----|-------------|
| 1 Mbps | 5 | 62.5 ns | 11 Tq | 4 Tq | 1 Tq | 75% |
| 500 kbps | 10 | 125 ns | 13 Tq | 2 Tq | 1 Tq | 87.5% |
| 250 kbps | 20 | 250 ns | 13 Tq | 2 Tq | 1 Tq | 87.5% |
| 125 kbps | 40 | 500 ns | 13 Tq | 2 Tq | 1 Tq | 87.5% |

---

## CAN-FD (CAN with Flexible Data-rate)

### A. 개요 및 배경

#### 1. 등장 배경: 왜 CAN-FD인가?

2010년대 들어 자동차 산업은 급격한 변화를 맞이했다. 자율주행, ADAS(Advanced Driver Assistance Systems), 고해상도 카메라, 레이더 센서, 그리고 고급 인포테인먼트 시스템의 등장으로 **차량 내부 데이터 처리량이 폭발적으로 증가**했다.

#### Classic CAN의 한계

1980년대 설계된 Classic CAN은 다음과 같은 근본적 한계에 직면했다:

| 한계 요소 | Classic CAN | 문제점 |
|----------|-------------|--------|
| **최대 전송 속도** | 1 Mbps (이론치) | 실제 필드에서는 EMI/노이즈 문제로 **500 kbps**를 주로 사용 |
| **데이터 용량** | 프레임당 최대 **8 bytes** | ADAS 센서 데이터, 카메라 프리뷰, OTA 펌웨어 전송에 턱없이 부족 |
| **프로토콜 오버헤드** | 매우 높음 | 8 바이트 데이터 전송 시 약 **47 비트**의 제어 비트 필요 (효율 약 57%) |

#### 실제 문제 상황 예시

```
시나리오 1: 카메라 데이터 전송
- 전방 카메라가 차선 인식 결과를 ADAS ECU에 전송
- 필요 데이터: 32 bytes (좌표, 신뢰도, 곡률 등)
- Classic CAN: 4개 프레임 필요 → 약 800 μs 소요 (500 kbps)
- 문제: 실시간성 저하, 버스 점유율 과다

시나리오 2: OTA 펌웨어 업데이트
- ECU 펌웨어 크기: 1 MB
- Classic CAN: 131,072개 프레임 필요
- 전송 시간: 약 30분 이상
- 문제: 업데이트 중 차량 사용 불가, 사용자 불편
```

#### CAN-FD의 해결책

Bosch는 2012년 CAN-FD 규격을 발표하며 다음 두 가지 핵심 문제를 해결했다:

1. **가변 데이터 속도 (Flexible Data-rate)**: 중재는 느리게, 데이터는 빠르게
2. **확장된 페이로드 (64 bytes)**: 한 번에 8배 많은 데이터 전송

**중요**: CAN-FD는 **하드웨어 변경을 최소화**하면서도 성능을 극적으로 향상시킨 **진화적 설계**이다. 기존 CAN 버스 구조(2-wire differential)를 그대로 사용하며, 중재 메커니즘도 호환된다.

---

#### 2. CAN-FD의 핵심 특징

#### A. 가변 데이터 속도 (Flexible Data-rate)

CAN-FD의 가장 혁신적인 특징은 **하나의 프레임 안에서 두 가지 전송 속도를 사용**한다는 점이다.

**Two-Stage Bitrate 개념**:

```
┌─────────────────────────────────────────────────────────────┐
│                      CAN-FD Frame                            │
├──────────────┬──────────────────────────┬───────────────────┤
│ Arbitration  │    Data Phase (Fast)     │  ACK & EOF        │
│   (Slow)     │                          │   (Slow)          │
├──────────────┼──────────────────────────┼───────────────────┤
│ 500 kbps     │     2-8 Mbps             │  500 kbps         │
└──────────────┴──────────────────────────┴───────────────────┘
       ↑                  ↑                        ↑
   Nominal BR         Data BR                Nominal BR
```

**1. Arbitration Phase (중재 구간): Nominal Bit Rate**

```
속도: 보통 500 kbps (Classic CAN과 동일)

구간:
- SOF (Start of Frame)
- Identifier (11-bit or 29-bit)
- Control bits (FDF, r0, BRS, ESI)
- DLC (Data Length Code)

목적:
- 여러 노드가 동시에 전송할 때 우선순위 결정
- Classic CAN과 동일한 Bitwise Arbitration 사용
- 버스 안정성 확보 (느린 속도 = 긴 비트 시간 = 동기화 용이)

왜 느리게?
- 중재 중에는 모든 노드가 버스 상태를 읽어야 함
- 케이블 길이가 긴 네트워크에서도 신호 전파 지연 허용
- Dominant/Recessive 판정의 정확성 확보
```

**2. Data Phase (데이터 구간): Data Bit Rate**

```
속도: 2 ~ 8 Mbps (Nominal의 4~16배)

구간:
- Data Field (0~64 bytes)
- CRC (17-bit or 21-bit)

목적:
- 실제 페이로드를 고속 전송
- 프레임 전송 시간 단축
- 버스 점유 시간 감소

왜 빠르게 가능?
- 중재가 끝나 송신 노드가 확정됨
- 한 노드만 전송하므로 충돌 위험 없음
- 짧은 케이블 구간에서만 고속 사용 (차량 내부 네트워크는 보통 5m 이내)
```

**속도 전환 제어: BRS 비트**

```
BRS (Bit Rate Switch) 비트:
- Control Field에 위치
- BRS = 0: Data Phase도 Nominal 속도 유지 (Classic CAN과 동일)
- BRS = 1: Data Phase를 Data Bit Rate로 전환

타이밍:
        SOF ... ID ... FDF=1, BRS=1 ... DLC
                                  ↓
        [여기서 속도 전환! 500k → 2M]
                                  ↓
                        Data Field (고속 전송)
                                  ↓
                        CRC Delimiter
                                  ↓
        [다시 속도 복귀! 2M → 500k]
                                  ↓
                        ACK ... EOF
```

**일반적인 속도 조합**:

| Nominal BR (Arbitration) | Data BR (Data Phase) | 비율 | 적용 |
|-------------------------|---------------------|------|------|
| 500 kbps | 2 Mbps | 4x | 일반적 설정 |
| 500 kbps | 4 Mbps | 8x | 짧은 케이블 |
| 1 Mbps | 5 Mbps | 5x | 고성능 시스템 |
| 500 kbps | 8 Mbps | 16x | 최대 성능 (실험적) |

**제약 사항**:
- Data BR은 Nominal BR의 최소 2배 이상 권장
- 케이블 길이가 길수록 Data BR 제한 (신호 반사, 지연)
- EMI 규제 준수 필요 (고속일수록 전자기 간섭 증가)

#### B. 확장된 데이터 길이 (Payload Extension)

**Classic CAN vs CAN-FD 비교**:

```
Classic CAN:
┌──────────────────────────────────┐
│ Data Field: 0 ~ 8 bytes          │
└──────────────────────────────────┘

CAN-FD:
┌──────────────────────────────────────────────────────────────┐
│ Data Field: 0 ~ 64 bytes (8배 증가)                           │
└──────────────────────────────────────────────────────────────┘
```

**DLC 매핑 테이블**:

| DLC (4-bit) | Binary | Classic CAN | CAN-FD | 비고 |
|------------|--------|-------------|--------|------|
| 0 | 0000 | 0 bytes | 0 bytes | 동일 |
| 1 | 0001 | 1 byte | 1 byte | 동일 |
| 2 | 0010 | 2 bytes | 2 bytes | 동일 |
| 3 | 0011 | 3 bytes | 3 bytes | 동일 |
| 4 | 0100 | 4 bytes | 4 bytes | 동일 |
| 5 | 0101 | 5 bytes | 5 bytes | 동일 |
| 6 | 0110 | 6 bytes | 6 bytes | 동일 |
| 7 | 0111 | 7 bytes | 7 bytes | 동일 |
| 8 | 1000 | 8 bytes | 8 bytes | 동일 |
| 9 | 1001 | 8 bytes (무시) | **12 bytes** | CAN-FD만 |
| 10 | 1010 | 8 bytes (무시) | **16 bytes** | CAN-FD만 |
| 11 | 1011 | 8 bytes (무시) | **20 bytes** | CAN-FD만 |
| 12 | 1100 | 8 bytes (무시) | **24 bytes** | CAN-FD만 |
| 13 | 1101 | 8 bytes (무시) | **32 bytes** | CAN-FD만 |
| 14 | 1110 | 8 bytes (무시) | **48 bytes** | CAN-FD만 |
| 15 | 1111 | 8 bytes (무시) | **64 bytes** | CAN-FD만 |

**주의**: Classic CAN에서 DLC > 8은 프로토콜 위반으로 간주되어 무시되거나 8로 처리된다.

**왜 불연속적인 크기인가? (12, 16, 20, 24, 32, 48, 64)**

```
이유:
1. CRC 계산 효율성
   - 특정 바이트 경계에서 CRC 알고리즘 성능 최적화

2. 메모리 정렬 (Alignment)
   - 대부분의 MCU는 4-byte (32-bit) 정렬 시 성능 최고
   - 8, 12, 16, 20, 24, 32... 모두 4의 배수

3. 실용성
   - 대부분의 응용에서 8의 배수가 아닌 크기는 사용 빈도 낮음
   - DLC 4비트로 16가지 경우만 표현 가능 → 실용적 크기만 선택
```

**프로토콜 오버헤드 개선**:

```
Classic CAN (8 bytes):
- Frame 구조: SOF(1) + ID(11) + Control(6) + Data(64) + CRC(15) + ACK(2) + EOF(7) + IFS(3)
- 총 비트: 109 bits
- 오버헤드: 45 bits
- 효율: 64 / 109 = 58.7%

CAN-FD (64 bytes):
- Frame 구조: SOF(1) + ID(11) + Control(~10) + Data(512) + CRC(21) + ACK(2) + EOF(7) + IFS(3)
- 총 비트: 약 567 bits
- 오버헤드: 55 bits
- 효율: 512 / 567 = 90.3%

→ CAN-FD는 페이로드가 클수록 효율 급증!
```

---

### B. 프레임 구조 및 메커니즘

#### 1. 프레임 구조 상세 분석 (Bit-level)

#### CAN-FD 프레임 다이어그램

```
Classic CAN Frame:
┌───┬────────┬───┬─────┬──────────┬───────┬───┬─────┬───┐
│SOF│ID(11b) │RTR│Ctrl │Data(0-8B)│CRC(15)│ACK│ EOF │IFS│
│ 1 │  11    │ 1 │ 4   │  0-64    │  15   │ 2 │  7  │ 3 │
└───┴────────┴───┴─────┴──────────┴───────┴───┴─────┴───┘
       ↑ 모두 동일 속도 (예: 500 kbps)


CAN-FD Frame:
┌───┬────────┬───┬───┬───┬───┬────┬─────────────────────┬─────────┬───┬─────┬───┐
│SOF│ID(11b) │r1 │FDF│res│BRS│ESI │DLC │   Data Field    │  CRC    │ACK│ EOF │IFS│
│ 1 │  11    │ 1 │ 1 │ 1 │ 1 │ 1  │ 4  │   (0-64 bytes)  │(17/21)  │ 2 │  7  │ 3 │
└───┴────────┴───┴───┴───┴───┴────┴─────────────────────┴─────────┴───┴─────┴───┘
  ↑ Slow (500k) ↑       ↑ Speed Switch!                ↑           ↑ Slow again
               Arbitration              Data Phase (Fast 2-8M)
```

#### 새로운 제어 비트 상세 설명

**1. FDF (Flexible Data-rate Format) 비트**

```
위치: Classic CAN의 r0 (reserved) 비트 자리

값:
- FDF = 0: Classic CAN 프레임
- FDF = 1: CAN-FD 프레임

목적:
- 수신 노드가 프레임 타입을 즉시 판별
- Classic CAN 컨트롤러는 FDF=1을 Form Error로 인식 (호환 불가)

타이밍:
- Arbitration Phase 초반에 전송됨
- 모든 노드가 읽을 수 있도록 Nominal 속도로 전송
```

**2. res (reserved) 비트**

```
위치: FDF 다음

값: 보통 0 (Dominant)

목적:
- 미래 확장을 위한 예약 비트
- 현재는 사용되지 않음

참고:
- Classic CAN의 r1 비트와 유사
- ISO 표준에서 추후 기능 추가 가능성
```

**3. BRS (Bit Rate Switch) 비트** ⭐

```
위치: res 비트 다음

값:
- BRS = 0: Data Phase도 Nominal 속도 유지
  (CAN-FD이지만 Classic CAN 속도로 전송, 주로 호환성 테스트용)
- BRS = 1: Data Phase를 Data Bit Rate로 전환

동작:
┌─────────────────────────────────────────────────────────┐
│ Time 0μs:  SOF, ID 전송 (500 kbps)                      │
│ Time 20μs: FDF=1, BRS=1 전송 (500 kbps)                 │
│            ↓                                             │
│            [BRS=1 샘플링 직후 속도 전환 시작]              │
│            ↓                                             │
│ Time 22μs: Data Field 전송 시작 (2 Mbps로 가속!)         │
│ Time 278μs: Data Field 전송 완료                         │
│            ↓                                             │
│            [CRC Delimiter 앞에서 속도 복귀]               │
│            ↓                                             │
│ Time 280μs: ACK, EOF 전송 (500 kbps로 복귀)              │
└─────────────────────────────────────────────────────────┘

핵심:
- BRS 비트 자체는 Nominal 속도로 전송됨
- BRS 비트 직후부터 고속 전환 시작
- CRC Delimiter부터 다시 Nominal 속도로 복귀
```

**4. ESI (Error State Indicator) 비트**

```
위치: BRS 비트 다음

값:
- ESI = 0 (Dominant): 송신 노드가 Error Active 상태
- ESI = 1 (Recessive): 송신 노드가 Error Passive 상태

목적:
- 수신 노드가 송신 노드의 에러 상태를 알 수 있음
- Classic CAN에는 없던 기능 (투명성 향상)

활용:
- Diagnostic 도구가 버스 품질 모니터링
- Error Passive 노드의 메시지는 신뢰도 낮음으로 판단 가능
- Gateway ECU가 Error Passive 노드를 격리 결정
```

**5. DLC (Data Length Code) - 확장**

```
Classic CAN:
- 4 bits: 0000(0) ~ 1111(15)
- 하지만 실제로는 0~8만 유효
- 9~15는 8로 해석됨

CAN-FD:
- 동일하게 4 bits
- 하지만 9~15가 새로운 의미를 가짐

매핑:
DLC    Classic    CAN-FD
0000   0 bytes    0 bytes
...
1000   8 bytes    8 bytes
1001   8 bytes    12 bytes  ← 차이 시작
1010   8 bytes    16 bytes
1011   8 bytes    20 bytes
1100   8 bytes    24 bytes
1101   8 bytes    32 bytes
1110   8 bytes    48 bytes
1111   8 bytes    64 bytes
```

---

#### 2. Stuff Bit Count & Fixed Stuff Bits

CAN-FD는 고속 전송 시 **비트 동기화 유지**를 위해 Bit Stuffing 메커니즘을 강화했다.

#### Classic CAN의 Bit Stuffing (복습)

```
규칙:
- 동일한 비트(0 또는 1)가 5개 연속으로 나타나면
- 자동으로 반대 비트를 삽입 (Stuff Bit)

예시:
원본:  1 1 1 1 1 1 0 0
       ↓
삽입:  1 1 1 1 1 [0] 1 0 0
                 ↑ Stuff Bit (반대 비트 삽입)

목적:
- 클럭 동기화 유지 (edge 생성)
- 수신 노드가 송신 노드의 타이밍에 동기화
```

#### CAN-FD의 새로운 Stuff Bit 메커니즘

**1. Stuff Bit Count (SBC)** ⭐

```
위치: Data Field와 CRC 사이 (CRC 직전)

구성:
- Stuff Bit Count: 3 bits (실제 삽입된 Stuff Bit의 개수 mod 8)
- Parity: 1 bit (Stuff Count의 parity)

목적:
- 송신자가 삽입한 Stuff Bit 개수를 수신자에게 알림
- 수신자가 Stuff Bit를 올바르게 제거했는지 검증
- 고속 전송 시 Stuff Error 확률 감소

동작:
송신 측:
1. Data Field 전송하며 Stuff Bit 삽입
2. 삽입된 Stuff Bit 개수 카운트 (예: 13개)
3. SBC = 13 mod 8 = 5 (101₂)
4. Parity = XOR(1,0,1) = 0
5. SBC + Parity = 1010₂ 전송

수신 측:
1. Data Field 수신하며 Stuff Bit 제거
2. 제거한 Stuff Bit 개수 카운트
3. SBC 필드 읽음 (예: 101₂ = 5)
4. 카운트가 일치하는지 확인 (13 mod 8 = 5? 맞음!)
5. Parity 검증 (XOR(1,0,1) = 0? 맞음!)
```

**2. Fixed Stuff Bits** ⭐

```
위치: CRC Delimiter 앞 특정 위치

특징:
- 동적 Stuffing과 달리 **고정된 위치**에 삽입
- 패턴: 규칙적인 간격으로 반대 비트 삽입

목적:
- 고속 Data Phase에서 동기화 보장
- CRC 필드가 길어져(17/21 bits) edge가 부족할 수 있음
- 강제로 edge를 생성하여 클럭 동기화 유지

패턴 예시:
CRC:  1 1 1 0 0 0 1 1 1 1 0
       ↓ (고정 위치마다 반대 비트 삽입)
삽입:  1 1 1 [0] 0 0 1 [0] 1 1 1 [0] 0
           ↑         ↑         ↑
        Fixed Stuff Bits (4비트마다 삽입)

주의:
- Fixed Stuff Bits는 카운트에 포함되지 않음 (SBC와 별개)
- CRC 계산 전에 삽입됨
```

**Stuff Bit 전체 흐름**:

```
송신 측:
┌──────────────────────────────────────────────────────┐
│ 1. Data Field 전송                                    │
│    - 동적 Bit Stuffing 수행 (5개 연속 → 반대 비트)     │
│    - 삽입된 Stuff Bit 개수 카운트                      │
│                                                       │
│ 2. Stuff Bit Count 필드 생성                          │
│    - SBC = 카운트 mod 8 (3 bits)                      │
│    - Parity = XOR(SBC bits) (1 bit)                   │
│    - SBC + Parity 전송 (4 bits)                       │
│                                                       │
│ 3. CRC 계산 및 전송                                    │
│    - CRC-17 or CRC-21 계산                            │
│    - CRC 전송 시 Fixed Stuff Bits 삽입                │
└──────────────────────────────────────────────────────┘

수신 측:
┌──────────────────────────────────────────────────────┐
│ 1. Data Field 수신                                    │
│    - Stuff Bit 감지 및 제거                           │
│    - 제거한 Stuff Bit 개수 카운트                      │
│                                                       │
│ 2. SBC 검증                                           │
│    - SBC 필드 읽음                                     │
│    - 카운트 mod 8 == SBC? (일치하면 OK)                │
│    - Parity 검증                                      │
│    - 불일치 시 → Stuff Error Frame 전송               │
│                                                       │
│ 3. CRC 검증                                           │
│    - Fixed Stuff Bits 제거                            │
│    - CRC 재계산하여 수신 CRC와 비교                    │
└──────────────────────────────────────────────────────┘
```

---

### C. 고속 통신 메커니즘

#### 1. TDC (Transmitter Delay Compensation)

고속 Data Phase에서 **반드시 필요한** 메커니즘이다.

#### 문제 상황

```
Classic CAN (500 kbps):
- Bit Time: 2 μs
- Transmitter Delay: 약 100 ns (Transceiver + 케이블)
- 지연 비율: 100ns / 2μs = 5% (무시 가능)

CAN-FD Data Phase (8 Mbps):
- Bit Time: 125 ns
- Transmitter Delay: 약 100 ns (동일)
- 지연 비율: 100ns / 125ns = 80% (!!)

→ 송신 노드가 자신이 보낸 신호를 버스에서 읽을 때
  이미 비트 시간의 80%가 경과함
  → Sample Point를 놓치거나 잘못된 비트 읽음
```

**Loop Delay의 구성**:

```
송신 노드 관점:

CAN Controller → Transceiver → CAN Bus → Transceiver → CAN Controller
     (TX)            (TX)         |          (RX)          (RX)
      |               |            |           |             |
      ↓               ↓            ↓           ↓             ↓
    MCU Pin      Physical       Cable      Physical       MCU Pin
                   Delay        Delay       Delay

Loop Delay = MCU TX → Transceiver TX → Bus → Transceiver RX → MCU RX
           ≈ 20ns + 30ns + 20ns (stub) + 30ns = 100ns

고속에서는 이 100ns가 치명적!
```

#### TDC의 해결 방법

**Secondary Sample Point (SSP)** 도입:

```
Classic CAN / CAN-FD Arbitration:
- 단일 Sample Point 사용
- Bit Time의 75~87.5% 위치에서 샘플링

CAN-FD Data Phase (TDC 활성화):
- Primary Sample Point (PSP): 기존 방식 (수신 신호용)
- Secondary Sample Point (SSP): 새로운 방식 (송신 노드 자신의 신호용)

SSP 위치 계산:
SSP = TX edge (송신 시점) + TDC Offset

예시:
- Data Bit Rate: 8 Mbps
- Bit Time: 125 ns
- Transmitter Delay: 100 ns (측정값)
- TDC Offset: 80 ns (Transmitter Delay의 약 80%)
- SSP: TX 후 80ns 시점에서 샘플링

결과:
- 송신 노드는 SSP에서 자신의 신호 읽음
- 송신 지연이 보상되어 정확한 비트 값 판정
```

**TDC 동작 흐름**:

```
시간축:
0ns    : TX edge (송신 시작)
         CAN Controller가 비트 송출
         
20ns   : MCU Pin → Transceiver 전파
         
50ns   : Transceiver → Bus 전파
         
80ns   : SSP (Secondary Sample Point)
         ★ 여기서 샘플링! (TDC Offset)
         자신이 보낸 비트를 읽음
         
100ns  : RX Pin에 신호 도착 (Loop Delay)
         하지만 이미 SSP에서 샘플링 완료!
         
125ns  : Bit Time 종료, 다음 비트 시작
```

**TDC 설정 파라미터**:

| 파라미터 | 설명 | 일반적인 값 |
|---------|------|-----------|
| **TDC Enable** | TDC 활성화 여부 | Data Phase에서 ON |
| **TDC Offset** | SSP 위치 (TX edge 기준) | Transmitter Delay의 50~80% |
| **TDC Filter Window** | 측정 윈도우 크기 | 1~2 TQ |
| **TDC Measurement** | 실제 측정된 지연 값 | 자동 측정 또는 수동 설정 |

**TDC 설정 예시 (STM32H7)**:

```c
// CAN-FD TDC 설정
hcan.Init.DataPrescaler = 1;          // 8 Mbps
hcan.Init.DataTimeSeg1 = 5;           // Phase_Seg1
hcan.Init.DataTimeSeg2 = 2;           // Phase_Seg2
hcan.Init.DataSyncJumpWidth = 2;      // SJW

// TDC 설정
hcan.Init.TransmitterDelayCompensation = ENABLE;
hcan.Init.TDCOffset = 5;              // 5 TQ (Transmitter Delay 보상)
hcan.Init.TDCFilter = 1;              // 필터 윈도우 1 TQ

HAL_FDCAN_Init(&hcan);
```

**TDC가 없으면 발생하는 문제**:

```
상황: Data Phase 8 Mbps, TDC OFF

송신 노드:
- 자신이 보낸 비트: Dominant (0)
- 하지만 Loop Delay로 인해 늦게 읽힘
- 다음 비트가 이미 시작된 후에야 이전 비트 도착
- 잘못된 비트로 오인 (0을 1로 읽음)
- Bit Error 발생!
- Error Frame 전송 → 통신 실패

결과:
- Data Phase 속도를 올릴수록 에러 급증
- 실질적으로 2 Mbps 이상 사용 불가

TDC 활성화 후:
- 모든 노드가 정확한 시점에 샘플링
- 8 Mbps도 안정적 통신 가능
```

---

#### 2. Throughput 계산 및 성능 비교

실제 데이터 전송 효율을 정량적으로 비교해보자.

#### Classic CAN Throughput

```
설정:
- Nominal Bit Rate: 500 kbps
- Payload: 8 bytes

프레임 구조:
┌─────┬──────┬─────┬────────┬──────┬─────┬─────┬─────┐
│ SOF │  ID  │ Ctrl│  Data  │ CRC  │ ACK │ EOF │ IFS │
│  1  │  11  │  6  │   64   │  15  │  2  │  7  │  3  │
└─────┴──────┴─────┴────────┴──────┴─────┴─────┴─────┘

Bit Stuffing 고려:
- 평균적으로 약 20% 추가 비트 발생
- 총 비트: 109 bits × 1.2 ≈ 131 bits

전송 시간:
- Time = 131 bits / 500 kbps = 262 μs

실제 Throughput:
- Payload: 64 bits
- Effective Throughput = 64 bits / 262 μs ≈ 244 kbps
- 효율 = 244 / 500 = 48.8%

프레임당 Overhead:
- 총 131 bits 중 64 bits만 실제 데이터
- Overhead = 131 - 64 = 67 bits (51.2%)
```

#### CAN-FD Throughput

```
설정:
- Nominal Bit Rate: 500 kbps (Arbitration)
- Data Bit Rate: 2 Mbps (Data Phase)
- Payload: 64 bytes

프레임 구조:
┌─────────────────┬──────────────────────┬─────────────────┐
│  Arbitration    │   Data Phase (Fast)  │  ACK & EOF      │
│   (Nominal)     │                      │   (Nominal)     │
├─────────────────┼──────────────────────┼─────────────────┤
│ SOF, ID, Ctrl   │ Data(512b) + CRC(21) │ ACK, EOF, IFS   │
│   ~30 bits      │     533 bits         │   ~12 bits      │
└─────────────────┴──────────────────────┴─────────────────┘

시간 계산:
1. Arbitration Phase:
   - 30 bits @ 500 kbps = 60 μs

2. Data Phase:
   - 533 bits @ 2 Mbps = 266.5 μs
   - (Bit Stuffing 약 10% 추가 → 293 μs)

3. ACK & EOF:
   - 12 bits @ 500 kbps = 24 μs

총 시간: 60 + 293 + 24 = 377 μs

실제 Throughput:
- Payload: 512 bits (64 bytes)
- Effective Throughput = 512 bits / 377 μs ≈ 1.36 Mbps
- 효율 = 1.36 / 2 = 68%

프레임당 Overhead:
- Arbitration: 30 bits
- CRC: 21 bits
- ACK/EOF: 12 bits
- 총 Overhead: 63 bits
- 효율: 512 / 575 = 89%
```

#### 성능 비교 요약

| 항목 | Classic CAN | CAN-FD | 향상 비율 |
|------|-------------|--------|----------|
| **Payload** | 8 bytes | 64 bytes | **8배** |
| **프레임 전송 시간** | 262 μs | 377 μs | 1.4배 (느림) |
| **실제 Throughput** | 244 kbps | 1.36 Mbps | **5.6배** |
| **프레임 효율** | 48.8% | 89% | **1.8배** |
| **버스 점유율** | 높음 | 낮음 | - |

**동일 데이터(64 bytes) 전송 비교**:

```
Classic CAN:
- 8개 프레임 필요
- 총 시간: 262 μs × 8 = 2,096 μs (약 2.1 ms)

CAN-FD:
- 1개 프레임으로 충분
- 총 시간: 377 μs

결과:
- CAN-FD는 Classic CAN 대비 5.6배 빠름!
- 버스 점유 시간 1/5.6로 감소 → 다른 메시지 전송 여유 증가
```

**실제 응용 시나리오**:

```
시나리오: 전방 카메라가 차선 검출 결과 전송
- 데이터 크기: 48 bytes (좌표, 곡률, 신뢰도 등)

Classic CAN:
- 6개 프레임 필요 (8×6 = 48)
- 전송 시간: 262 μs × 6 = 1,572 μs
- 버스 부담 높음

CAN-FD:
- 1개 프레임 (DLC=14, 48 bytes)
- Data Phase: 48×8 = 384 bits @ 2 Mbps = 192 μs
- 총 시간: 60 + 192 + 24 = 276 μs
- 5.7배 빠름!

효과:
- ADAS 시스템 응답 시간 단축
- 차선 유지 보조(LKA) 성능 향상
- 다른 센서(레이더, 초음파)와 동시 통신 가능
```

---

#### 3. 프레임 구조 시각화 (Detailed Diagram)

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                          CAN-FD Frame (BRS=1, 64 bytes)                      │
└──────────────────────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────────────────────┐
│ Phase 1: Arbitration (Nominal Bit Rate: 500 kbps)                             │
├────────────────────────────────────────────────────────────────────────────────┤
│ ┌───┬──────────────┬───┬───┬───┬───┬───┬──────────┐                          │
│ │SOF│ Identifier   │r1 │FDF│res│BRS│ESI│   DLC    │                          │
│ │ 1 │   11 bits    │ 1 │ 1 │ 1 │ 1 │ 1 │  4 bits  │                          │
│ └───┴──────────────┴───┴───┴───┴───┴───┴──────────┘                          │
│                                     ↑                                          │
│                          BRS=1: 여기서 속도 전환!                               │
└────────────────────────────────────────────────────────────────────────────────┘
                                      ↓
┌────────────────────────────────────────────────────────────────────────────────┐
│ Phase 2: Data Phase (Data Bit Rate: 2 Mbps)                                   │
├────────────────────────────────────────────────────────────────────────────────┤
│ ┌─────────────────────────────────────────────────────────────────────┐       │
│ │                      Data Field (64 bytes = 512 bits)               │       │
│ │                                                                      │       │
│ │  [Byte 0][Byte 1][Byte 2]...[Byte 63]                               │       │
│ │                                                                      │       │
│ │  + Dynamic Bit Stuffing (5개 연속 → 반대 비트 삽입)                   │       │
│ └─────────────────────────────────────────────────────────────────────┘       │
│                                      ↓                                         │
│ ┌─────────────────────────────────────────┐                                   │
│ │ Stuff Bit Count (SBC) + Parity: 4 bits  │                                   │
│ └─────────────────────────────────────────┘                                   │
│                                      ↓                                         │
│ ┌─────────────────────────────────────────┐                                   │
│ │        CRC Field (21 bits)              │                                   │
│ │  + Fixed Stuff Bits (4비트마다 삽입)      │                                   │
│ └─────────────────────────────────────────┘                                   │
│                                      ↓                                         │
│ ┌───────────────────────────────────┐                                         │
│ │  CRC Delimiter (1 bit, Recessive) │                                         │
│ └───────────────────────────────────┘                                         │
│                          ↑                                                     │
│               여기서 다시 Nominal 속도로 복귀!                                   │
└────────────────────────────────────────────────────────────────────────────────┘
                          ↓
┌────────────────────────────────────────────────────────────────────────────────┐
│ Phase 3: Acknowledge & End (Nominal Bit Rate: 500 kbps)                       │
├────────────────────────────────────────────────────────────────────────────────┤
│ ┌─────────────────┬─────────────────┬────────────────────────┐                │
│ │ ACK Slot (1bit) │ ACK Delim (1bit)│   EOF (7 bits)         │                │
│ │   Dominant      │   Recessive     │   All Recessive        │                │
│ └─────────────────┴─────────────────┴────────────────────────┘                │
│                                      ↓                                         │
│ ┌───────────────────────────────────┐                                         │
│ │ IFS (Inter-Frame Space, 3 bits)   │                                         │
│ └───────────────────────────────────┘                                         │
└────────────────────────────────────────────────────────────────────────────────┘

타이밍 요약:
├──────────┼────────────────────────────────────┼──────────┤
  Arb(60μs)     Data Phase (293μs)               ACK(24μs)
  @ 500k              @ 2M                          @ 500k
                                                   
총 377μs, 실제 Throughput: 1.36 Mbps
```

---

### D. 호환성 및 하드웨어

#### 1. CAN-FD Tolerant Mode & 호환성

#### 호환성 문제

**Non-Tolerant 상황**:

```
네트워크 구성:
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│ CAN-FD Node │─────│ Classic CAN │─────│ CAN-FD Node │
│   (ECU 1)   │     │   (ECU 2)   │     │   (ECU 3)   │
└─────────────┘     └─────────────┘     └─────────────┘
       │                   │                   │
       └───────────────────┴───────────────────┘
                    CAN Bus

문제 발생:
Time 0ms:
- ECU 1이 CAN-FD 프레임 전송 (FDF=1)
- ECU 3은 정상 수신

Time 0.02ms:
- ECU 2 (Classic CAN)가 FDF=1 비트를 읽음
- Classic CAN 규격에서 FDF 위치는 "r0 (reserved, must be 0)"
- FDF=1은 프로토콜 위반! → Form Error 감지
- Error Frame 전송! (6 bits Dominant)

Time 0.03ms:
- 버스 전체에 Error Frame 전파
- ECU 1과 ECU 3의 전송이 중단됨
- 모든 노드가 재전송 시도
- 다시 ECU 2가 Error Frame 전송
- 무한 루프! 버스 마비!

결과:
- CAN-FD와 Classic CAN 혼재 시 통신 불가
- 네트워크 전체 다운
```

#### CAN-FD Tolerant 솔루션

**ISO 11898-1:2015의 Tolerant 모드**:

```
Tolerant Classic CAN Controller:
- FDF=1 비트를 허용 (Form Error로 간주하지 않음)
- CAN-FD 프레임을 무시하되, Error Frame을 전송하지 않음
- 자신이 처리할 수 있는 Classic CAN 프레임만 수신

동작:
Time 0ms:
- CAN-FD Node가 FDF=1 프레임 전송

Time 0.02ms:
- Tolerant Classic Node가 FDF=1 읽음
- "나는 처리 못하지만, 에러는 아니야" → 무시
- Error Frame 전송 안 함!

Time 0.3ms:
- CAN-FD 프레임 전송 완료
- 버스는 정상 상태 유지

제약:
- Tolerant Node는 여전히 CAN-FD 프레임 데이터를 읽지 못함
- 단지 버스를 망가뜨리지 않을 뿐
```

**실무적 해결책**:

```
방법 1: 네트워크 분리 (권장)
┌─────────────────────────────────────────┐
│     Powertrain CAN (CAN-FD only)        │
│  ┌──────┐  ┌──────┐  ┌──────┐          │
│  │Engine│  │Trans │  │Hybrid│          │
│  └──────┘  └──────┘  └──────┘          │
└─────────────┬───────────────────────────┘
              │ Gateway ECU
┌─────────────┴───────────────────────────┐
│     Body CAN (Classic CAN only)         │
│  ┌──────┐  ┌──────┐  ┌──────┐          │
│  │Door  │  │Light │  │HVAC  │          │
│  └──────┘  └──────┘  └──────┘          │
└─────────────────────────────────────────┘

장점:
- 각 버스가 독립적으로 동작
- 성능과 비용의 최적 균형
- Gateway가 필요한 메시지만 변환

단점:
- Gateway ECU 추가 비용
- 복잡도 증가

방법 2: 점진적 마이그레이션
Phase 1: Classic CAN만 사용
Phase 2: Tolerant Classic 노드로 교체
Phase 3: CAN-FD 노드 추가 (BRS=0, 저속 모드)
Phase 4: 모든 노드 CAN-FD로 교체 후 고속 모드(BRS=1) 활성화

방법 3: Filter/Mask 설정
- Classic 노드가 CAN-FD 메시지 ID를 수신 대상에서 제외
- 하지만 브로드캐스트 특성상 완전 차단은 불가
```

---

#### 2. CRC 알고리즘 강화

데이터가 8배 길어지면서, 에러 검출 확률을 유지하기 위해 CRC도 강화되었다.

#### Classic CAN CRC (복습)

```
CRC-15:
- Polynomial: 0x4599 (100 0101 1001 1001₂)
- 보호 범위: 최대 127 bits (SOF ~ Data End)
- Hamming Distance: 최대 6

특징:
- 최대 5비트 에러 검출 보장
- 127 bits 이하에서 매우 효과적
```

#### CAN-FD CRC

**선택 알고리즘**:

| Payload 크기 | CRC 타입 | 비트 수 | Polynomial | 보호 범위 |
|-------------|---------|--------|------------|----------|
| **≤ 16 bytes** | CRC-17 | 17 bits | 0x3685B | ~200 bits |
| **> 16 bytes** | CRC-21 | 21 bits | 0x302899 | ~600 bits |

**CRC-17 상세**:

```
사용 조건:
- Data Field ≤ 16 bytes (128 bits)

Polynomial:
- 0x3685B = 11 0110 1000 0101 1011₂
- 18차 다항식 (최고차 항 포함)

보호 범위:
- SOF부터 Data Field 끝까지
- Stuff Bit Count 포함
- 최대 약 200 bits

Hamming Distance:
- HD = 6 (최대 5비트 에러 검출 보장)
```

**CRC-21 상세**:

```
사용 조건:
- Data Field > 16 bytes (> 128 bits)

Polynomial:
- 0x302899 = 11 0000 0010 1000 1001 1001₂
- 22차 다항식

보호 범위:
- SOF부터 Data Field 끝까지
- 최대 64 bytes = 512 bits
- Stuff Bit Count 포함
- 총 약 600 bits

Hamming Distance:
- HD = 6 (최대 5비트 에러 검출 보장)

왜 21 bits?
- 512 bits 페이로드를 안전하게 보호하려면
- 최소 log₂(512) ≈ 9 bits 필요
- 하지만 Hamming Distance 유지 위해 21 bits 사용
- 에러 검출 확률: 1 - 2^(-21) ≈ 99.99995%
```

**CRC 계산 예시 (Python)**:

```python
def crc17_canfd(data):
    """
    CAN-FD CRC-17 계산
    Polynomial: 0x3685B
    """
    poly = 0x3685B
    crc = 0
    
    for byte in data:
        crc ^= (byte << 9)  # CRC 레지스터 최상위에 데이터 삽입
        
        for _ in range(8):
            if crc & 0x10000:  # 최상위 비트가 1이면
                crc = (crc << 1) ^ poly
            else:
                crc <<= 1
            crc &= 0x1FFFF  # 17비트로 마스킹
    
    return crc

# 사용 예시
data = b'\x01\x02\x03\x04'  # 4 bytes
crc = crc17_canfd(data)
print(f"CRC-17: 0x{crc:05X}")  # 예: 0x1A3F2
```

**CRC-21 계산 (유사)**:

```python
def crc21_canfd(data):
    """
    CAN-FD CRC-21 계산
    Polynomial: 0x302899
    """
    poly = 0x302899
    crc = 0
    
    for byte in data:
        crc ^= (byte << 13)  # CRC 레지스터 최상위에 데이터 삽입
        
        for _ in range(8):
            if crc & 0x100000:  # 최상위 비트가 1이면
                crc = (crc << 1) ^ poly
            else:
                crc <<= 1
            crc &= 0x1FFFFF  # 21비트로 마스킹
    
    return crc
```

**에러 검출 확률 비교**:

| CRC 타입 | 비트 수 | 단일 비트 에러 | 2비트 에러 | Burst 에러 (≤CRC 길이) | Random 에러 |
|---------|--------|--------------|-----------|----------------------|------------|
| CRC-15 | 15 | 100% | 100% | 100% | 99.997% (1-2^-15) |
| CRC-17 | 17 | 100% | 100% | 100% | 99.9992% (1-2^-17) |
| CRC-21 | 21 | 100% | 100% | 100% | 99.99995% (1-2^-21) |

**실무적 의미**:

```
Classic CAN (8 bytes, CRC-15):
- 에러 검출 실패 확률: 0.003% (30 ppm)
- 차량 수명 동안 미검출 에러: 극히 드물

CAN-FD (64 bytes, CRC-21):
- 에러 검출 실패 확률: 0.00005% (0.5 ppm)
- 64배 많은 데이터에도 불구하고 더 안전!

결론:
- CAN-FD는 페이로드 증가에도 불구하고
  에러 검출 성능을 유지 또는 향상시킴
```

---

#### 3. Hardware 요구사항

CAN-FD를 사용하려면 **Controller와 Transceiver 모두** CAN-FD를 지원해야 한다.

#### A. CAN Controller (MCU 내장)

**주요 CAN-FD Controller IP**:

```
1. Bosch M_CAN IP Core
   - 가장 널리 사용되는 CAN-FD 컨트롤러
   - ISO 11898-1:2015 완전 호환
   - Message RAM, Filter, Tx/Rx FIFO 지원

   탑재 MCU:
   - NXP: S32K series (S32K144, S32K148, S32K344)
   - Infineon: AURIX TC3xx series
   - STMicroelectronics: STM32G4, STM32H7, STM32U5
   - Renesas: RH850/U2A
   - TI: TMS570LC43xx

2. Renesas R-CAN-FD
   - Renesas 독자 개발
   - RH850, RA series에 탑재

3. Microchip CAN-FD Controller
   - PIC32, SAM series

4. NXP FlexCAN-FD
   - S32K, i.MX RT series
```

**STM32H7 CAN-FD 설정 예시**:

```c
// FDCAN (CAN-FD) 초기화
FDCAN_HandleTypeDef hfdcan1;

void CANFD_Init(void) {
    hfdcan1.Instance = FDCAN1;
    
    // Nominal (Arbitration) Phase: 500 kbps
    hfdcan1.Init.NominalPrescaler = 1;
    hfdcan1.Init.NominalSyncJumpWidth = 8;
    hfdcan1.Init.NominalTimeSeg1 = 31;      // Prop + Phase1
    hfdcan1.Init.NominalTimeSeg2 = 8;       // Phase2
    // Bit Time = 1 + 31 + 8 = 40 TQ
    // @ 20MHz: 20MHz / (1 × 40) = 500 kbps
    
    // Data Phase: 2 Mbps
    hfdcan1.Init.DataPrescaler = 1;
    hfdcan1.Init.DataSyncJumpWidth = 2;
    hfdcan1.Init.DataTimeSeg1 = 7;          // Prop + Phase1
    hfdcan1.Init.DataTimeSeg2 = 2;          // Phase2
    // Bit Time = 1 + 7 + 2 = 10 TQ
    // @ 20MHz: 20MHz / (1 × 10) = 2 Mbps
    
    // TDC (Transmitter Delay Compensation)
    hfdcan1.Init.TxDelayCompensationEnable = ENABLE;
    hfdcan1.Init.TxDelayCompensationOffset = 5;  // 5 TQ
    hfdcan1.Init.TxDelayCompensationFilter = 1;
    
    // Frame Format
    hfdcan1.Init.FrameFormat = FDCAN_FRAME_FD_BRS;  // CAN-FD with BRS
    hfdcan1.Init.Mode = FDCAN_MODE_NORMAL;
    
    // Message RAM
    hfdcan1.Init.StdFiltersNbr = 1;
    hfdcan1.Init.ExtFiltersNbr = 0;
    hfdcan1.Init.TxFifoQueueElmtsNbr = 3;
    hfdcan1.Init.TxFifoQueueMode = FDCAN_TX_FIFO_OPERATION;
    
    HAL_FDCAN_Init(&hfdcan1);
    HAL_FDCAN_Start(&hfdcan1);
}
```

#### B. CAN Transceiver

**Classic CAN Transceiver는 CAN-FD에 사용 불가!**

```
Classic CAN Transceiver (예: TJA1050):
- 최대 속도: 1 Mbps
- Slew Rate: 느림 (EMI 감소 목적)
- 문제: 2 Mbps 이상에서 신호 왜곡 발생
       → 비트 에러 급증

CAN-FD Transceiver 필수 특성:
- 높은 Slew Rate (빠른 신호 전환)
- Low-delay (지연 최소화, TDC 정확도)
- EMI 규제 준수 (고속에서도 전자기 간섭 최소화)
```

**주요 CAN-FD Transceiver**:

| 제조사 | 모델 | 최대 속도 | 특징 | 가격 |
|--------|------|----------|------|------|
| **NXP** | TJA1043 | 2 Mbps | 저비용, 일반용 | $0.5 |
| **NXP** | TJA1044 | 5 Mbps | 고속, 표준 | $0.8 |
| **NXP** | TJA1145 | 5 Mbps | Gateway용, Wake-up | $1.5 |
| **TI** | TCAN1044 | 5 Mbps | 고속, 저전력 | $0.9 |
| **TI** | TCAN1046 | 8 Mbps | 최고속 | $1.2 |
| **Microchip** | MCP2562FD | 8 Mbps | 최고속, 고온 동작 | $1.0 |
| **Infineon** | TLE9252VSJ | 5 Mbps | 차량용, AEC-Q100 | $1.5 |

**Transceiver 선택 기준**:

```
Data Bit Rate → Transceiver 선택:
- 2 Mbps:  TJA1043 (저비용)
- 5 Mbps:  TJA1044, TCAN1044 (일반적)
- 8 Mbps:  MCP2562FD, TCAN1046 (고성능)

케이블 길이 → 최대 속도:
- < 5m:   8 Mbps 가능 (차량 내부)
- 5-20m:  5 Mbps 권장
- > 20m:  2 Mbps 제한

EMI 규제:
- CISPR 25 (차량용 EMC)
- ISO 11452 (전자기 내성)
- Transceiver 데이터시트 확인 필수
```

**회로 구성 예시**:

```
┌─────────────┐         ┌──────────────┐
│   MCU       │         │ Transceiver  │
│  (STM32H7)  │         │  (TJA1044)   │
│             │         │              │
│  FDCAN1_TX  ├────────>│ TXD          │
│  FDCAN1_RX  │<────────┤ RXD          │
│             │         │              │
│  GPIO (STB) ├────────>│ STB (Standby)│
│             │         │              │
│  +5V        ├────────>│ VCC          │
│  GND        ├────────>│ GND          │
│             │         │              │
│             │         │ CANH ────────┼───> CAN Bus
│             │         │ CANL ────────┼───> CAN Bus
└─────────────┘         └──────────────┘
                               │
                        ┌──────┴──────┐
                        │ 120Ω        │  Termination
                        │ (양 끝단만)  │  (Both ends only)
                        └─────────────┘
```

**전원 및 핀 배치 주의사항**:

```
1. 전원 Decoupling:
   - VCC 핀 근처에 100nF + 10μF 캐패시터
   - GND 평면 최대한 넓게 (EMI 감소)

2. 신호 라우팅:
   - TX/RX 선을 짧게 (< 10cm)
   - CANH/CANL을 꼬임 쌍선(Twisted Pair)으로
   - 고속 신호선 주변에 접지 가드 트랙

3. Termination:
   - 버스 양 끝에만 120Ω 저항
   - Stub 길이 < 30cm (신호 반사 방지)

4. Protection:
   - TVS 다이오드로 ESD 보호 (양방향, 24V)
   - CAN Bus에 ferrite bead (EMI 필터)
```

---

#### 4. CAN vs CAN-FD 종합 비교

| 특징 | Classic CAN | CAN-FD | 비고 |
|------|-------------|--------|------|
| **표준** | ISO 11898-1:2003 | ISO 11898-1:2015 | |
| **최대 데이터 속도** | 1 Mbps | 최대 8 Mbps (이론) | Data Phase만 |
| **Arbitration 속도** | 고정 (예: 500k) | 고정 (예: 500k) | 동일 |
| **Data Phase 속도** | N/A (고정) | 가변 (2~8M) | BRS=1 시 |
| **최대 Payload** | 8 bytes | 64 bytes | 8배 증가 |
| **DLC 범위** | 0~8 (9~15 무시) | 0~8, 12, 16, 20, 24, 32, 48, 64 | |
| **CRC** | CRC-15 (15 bits) | CRC-17 / CRC-21 (17/21 bits) | 페이로드에 따라 |
| **Stuff Bit** | Dynamic only | Dynamic + Fixed + SBC | 동기화 강화 |
| **TDC** | 없음 | 필수 (고속 시) | Transmitter Delay 보상 |
| **FDF 비트** | 없음 (r0=0) | FDF=1 | 프레임 타입 식별 |
| **BRS 비트** | 없음 | BRS=0/1 | 속도 전환 제어 |
| **ESI 비트** | 없음 | ESI=0/1 | 에러 상태 표시 |
| **프레임 효율** | ~58% (8B) | ~90% (64B) | Overhead 비율 |
| **실제 Throughput** | ~244 kbps (500k nominal) | ~1.36 Mbps (2M data) | 5.6배 향상 |
| **호환성** | 모든 CAN | CAN-FD만 (Tolerant 제외) | 하위 호환 안 됨 |
| **Transceiver** | 일반 CAN | CAN-FD 전용 (고속 지원) | 고속 Slew Rate 필요 |
| **MCU Controller** | 기본 CAN | M_CAN IP 등 | CAN-FD 지원 필수 |
| **복잡도** | 낮음 | 중간 | Bit Timing 설정 복잡 |
| **비용** | 낮음 (~$2-4) | 중간 (~$3-7) | 50-75% 증가 |
| **주요 용도** | Body, Comfort | Powertrain, ADAS, Security | |
| **OTA 펌웨어 업데이트** | 매우 느림 (30분+) | 빠름 (2-5분) | 64B 페이로드 |
| **AUTOSAR SecOC** | 공간 부족 (8B) | 적합 (64B) | MAC + Freshness |
| **EMI 민감도** | 낮음 | 높음 (고속 시) | 케이블 품질 중요 |
| **케이블 길이 제한** | ~40m (1M) | ~5m (8M), ~15m (2M) | 속도 반비례 |

---

### E. CAN-FD 주요 Use Cases

CAN-FD가 실제 차량 개발에서 어떤 문제를 해결하는지 세 가지 핵심 사례를 중심으로 살펴본다.

---

#### 1. 펌웨어 OTA (Over-The-Air) 업데이트

**문제 배경**:

```
현대 차량의 ECU 수: 평균 70~100개
ECU 하나의 펌웨어 크기: 수백 KB ~ 수 MB

Classic CAN으로 1 MB 펌웨어 전송:
- UDS(ISO 14229) 기반 전송 단위: 최대 7 bytes (CAN 8B - 1B 헤더)
- 필요 프레임 수: 1,048,576 / 7 ≈ 149,797 프레임
- 전송 시간 (500 kbps): 약 30분 이상
- 문제: 업데이트 중 차량 사용 불가, 정비소 전용 작업
```

**CAN-FD 적용 후**:

```
CAN-FD로 1 MB 펌웨어 전송:
- UDS + CAN-FD: 최대 62 bytes 페이로드 활용
- 필요 프레임 수: 1,048,576 / 62 ≈ 16,912 프레임
- Data Phase 2 Mbps: 약 2~3분
- 효과: 기존 대비 10배 이상 단축

실차 적용 예 (OTA 아키텍처):
┌─────────────────────────────────────────────────────────┐
│ OTA Server (Cloud)                                      │
│       ↓ (5G / LTE)                                     │
│ Telematics ECU (게이트웨이)                              │
│       ↓ (CAN-FD, 2 Mbps)                               │
│  ┌─────────────┬─────────────┬─────────────┐           │
│  │  Engine ECU  │  Brake ECU  │  ADAS ECU   │           │
│  └─────────────┴─────────────┴─────────────┘           │
└─────────────────────────────────────────────────────────┘

프로토콜 스택:
- UDS (ISO 14229): 진단/업데이트 서비스 정의
- ISO-TP (ISO 15765-2): 64 bytes 초과 시 분할/재조립
- CAN-FD: 물리/데이터 링크 계층 (64B 프레임 전송)
```

**보안 연계**:

```
OTA 업데이트에는 반드시 보안이 수반된다:
1. Code Signing: 펌웨어 이미지에 디지털 서명
2. Secure Boot: ECU 부팅 시 서명 검증 → 위변조된 펌웨어 거부
3. CAN-FD + SecOC: 전송 중 HMAC으로 메시지 무결성 보장
4. Rollback Protection: 이전 버전으로의 다운그레이드 차단
```

---

#### 2. 카메라 데이터 프리뷰 전송

**문제 배경**:

```
ADAS(첨단 운전자 보조 시스템)에서 카메라 데이터의 역할:
- 차선 인식 (LKA: Lane Keeping Assist)
- 보행자 감지 (AEB: Autonomous Emergency Braking)
- 표지판 인식 (TSR: Traffic Sign Recognition)
- 주차 보조 (SVM: Surround View Monitor)

카메라 처리 결과 (압축/요약된 메타데이터):
- 차선 경계선 좌표: 2 × 10점 × 4 bytes = 80 bytes
- 감지 객체 목록: 객체당 16 bytes × 5개 = 80 bytes
- 신뢰도, 곡률, 속도 추정: 24 bytes
- 합계: 약 48~64 bytes

주의: 원본 영상(RAW 이미지)은 CAN-FD로도 전송 불가.
      원본은 Automotive Ethernet(SOME/IP)이 담당.
      CAN-FD가 전송하는 것은 카메라 AI 처리 결과(메타데이터).
```

**Classic CAN vs CAN-FD 비교**:

```
48 bytes 메타데이터 전송:

Classic CAN (500 kbps):
- 6개 프레임 (8 × 6 = 48 bytes)
- 프레임당: SOF+ID+Ctrl+Data+CRC+ACK+EOF = 약 111 bits
- 총 비트: 666 bits
- 전송 시간: 666 / 500,000 = 1,332 μs (1.3 ms)

CAN-FD (500k Nominal / 2M Data):
- 1개 프레임 (DLC=14, 48 bytes)
- Arbitration Phase: 40 bits @ 500k = 80 μs
- Data Phase: 48×8 = 384 bits @ 2M = 192 μs
- 합계: 약 280 μs

결과: 4.7배 빠름, 버스 점유 시간 1/4로 감소
→ 30Hz 카메라 기준: 30ms 주기에서 여유 증가 → 다른 센서 동시 수용
```

**실시간성 향상 효과**:

```
자율주행에서 지연 시간(Latency)의 영향:
- 차속 100 km/h = 27.8 m/s
- 카메라 → ADAS ECU 지연 1ms 줄이면 → 2.78 cm 더 빨리 반응
- CAN-FD로 1ms 단축 → 불필요한 급제동 감소, 승차감 향상
```

---

#### 3. XCP Calibration (캘리브레이션 프로토콜)

**XCP(Universal Measurement and Calibration Protocol)란?**

```
XCP는 ECU 개발 단계에서 사용하는 "ECU 내부 메모리 실시간 접근 프로토콜"이다.

목적:
1. Measurement (측정): ECU 내부 변수를 실시간으로 PC에서 모니터링
   - 예: 엔진 목표 연료량, 점화 각도, PID 제어 변수들
2. Calibration (캘리브레이션): ECU Map/Parameter를 실시간으로 수정
   - 예: 연료 분사 Map(RPM × 부하 → 분사량) 세밀 조정

계층:
CCP (CAN Calibration Protocol) → XCP의 전신 (CAN 기반)
XCP (XCP on CAN)               → 현재 표준 (ASAM MCD-1 XCP)
XCP on CAN-FD                  → CAN-FD 지원 확장
XCP on Ethernet                → 고속 대역폭 필요 시

사용 시점:
- 엔진 튜닝 단계 (Powertrain 팀)
- ADAS 알고리즘 파라미터 튜닝 (자율주행 팀)
- 배터리 BMS 파라미터 조정 (전기차 팀)
- 정비소 진단 장비 (OBD-II 확장)
```

**XCP 기본 동작 (Command/Response)**:

```
XCP 통신 구조:
┌──────────┐    CAN/CAN-FD    ┌──────────┐
│  Master  │  ─────────────→  │  Slave   │
│  (PC/   │                   │  (ECU)   │
│  Vector  │  ←─────────────  │          │
│  CANape) │                  └──────────┘

명령 흐름:
1. CONNECT: 연결 시작, ECU 정보 수신
2. GET_ID: ECU 식별 정보 조회
3. SET_MTA: 접근할 메모리 주소 설정 (Memory Transfer Address)
4. DOWNLOAD: ECU 메모리에 데이터 쓰기 (Calibration)
5. UPLOAD: ECU 메모리에서 데이터 읽기 (Measurement)
6. SHORT_UPLOAD: 짧은 데이터 즉시 읽기
7. DAQ (Data Acquisition): 주기적 자동 전송 설정
8. DISCONNECT: 연결 종료
```

**XCP에서 CAN-FD가 필요한 이유**:

```
Classic CAN (8 bytes) 한계:
- DOWNLOAD 명령어 헤더: 3 bytes
- 실제 전송 가능 데이터: 5 bytes
- Map 1개 크기: 16×16 × 4 bytes = 1,024 bytes
- 필요 프레임 수: 1024 / 5 = 205 프레임
- 맵 업로드/다운로드 시간: ~수 초

CAN-FD (64 bytes) 개선:
- DOWNLOAD 명령어 헤더: 3 bytes
- 실제 전송 가능 데이터: 61 bytes
- 필요 프레임 수: 1024 / 61 = 17 프레임
- 속도: 12배 향상 → 실시간 튜닝 체감 향상

실무 의미:
- 엔진 Map 한 줄 수정 → 즉시 반영 확인 → 다시 수정 반복
- Classic CAN: 수정-확인 사이클이 느려 개발 생산성 저하
- CAN-FD: 수정 즉시 반영되어 다이나모(Dynamometer) 시험 효율 대폭 향상
```

**XCP DAQ (Data Acquisition) 모드**:

```
DAQ 모드: ECU가 스스로 측정값을 주기적으로 전송하는 방식

설정:
1. Master가 "10ms마다 EngineRPM, FuelInj, IgnAngle 보내라" 명령
2. ECU가 해당 메모리 주소를 스캔하여 CAN-FD 프레임으로 자동 전송
3. Master(CANape)가 수신하여 실시간 그래프 표시

CAN-FD 효과:
- 한 프레임에 많은 변수를 한 번에 전송 가능
- Classic CAN: EngineRPM(2B) + FuelInj(4B) + IgnAngle(2B) = 8B → 딱 한 프레임
  변수 추가 시 → 새 프레임 ID 필요
- CAN-FD: 동일 64B 프레임에 수십 개 변수 동시 전송
  변수 추가해도 기존 ID 유지 → DBC/A2L 관리 간소화
```

**개발 도구**:

| 도구 | 제조사 | 기능 |
|------|--------|------|
| **CANape** | Vector Informatik | XCP Master, Calibration/Measurement 전용 |
| **INCA** | ETAS | ECU 캘리브레이션 및 ECU 개발 |
| **MDA** | Vector | Measurement Data Analyzer |
| **A2L 파일** | ASAM 표준 | XCP용 ECU 메모리 레이아웃 기술 파일 (DBC의 XCP 버전) |

```
A2L 파일이란:
- DBC 파일이 CAN ID와 Signal을 정의하듯
- A2L 파일은 ECU 내부 변수의 메모리 주소와 데이터 타입을 정의
- XCP는 A2L을 읽어서 어느 주소에서 어느 변수를 읽을지 결정

예:
/begin MEASUREMENT EngineSpeed
  LONG_IDENTIFIER "엔진 회전수 측정값"
  ECU_ADDRESS 0x20001000        ← ECU RAM 주소
  DATATYPE UWORD                ← 2 bytes unsigned
  CONVERSION Engine_Speed_Conv  ← 변환 공식 참조
/end MEASUREMENT
```

---

#### 4. Use Case 비교 요약

| 사용 사례 | Classic CAN 한계 | CAN-FD 해결 | 핵심 이점 |
|----------|-----------------|------------|----------|
| **OTA 펌웨어 업데이트** | 30분+ (7B 단위) | 2~3분 (62B 단위) | 업데이트 시간 10배 단축 |
| **카메라 메타데이터** | 6 프레임 필요, 1.3ms | 1 프레임, 280μs | 4.7배 빠름, 버스 부하 감소 |
| **XCP Calibration** | 맵 전송 느림, 개발 비효율 | 12배 빠른 전송, 실시간 튜닝 | 개발 생산성 대폭 향상 |
| **AUTOSAR SecOC** | 8B에서 MAC 공간 부족 | 64B로 MAC+데이터 동시 전송 | 보안 메시지 가능 |

---

## CAN 통신의 보안 취약점

CAN 프로토콜은 1986년 설계 당시 **폐쇄형 차량 내부 네트워크**를 전제로 개발되었다. 따라서 **외부 공격자의 침입을 고려하지 않았으며**, 보안 메커니즘이 전혀 존재하지 않는다.

그러나 현대 자동차는 **OBD-II 포트, 텔레매틱스, 무선 통신(Wi-Fi, Bluetooth, 5G)** 등을 통해 외부와 연결되면서, CAN 네트워크가 공격 대상이 되었다.

**CAN 프로토콜의 근본적인 보안 문제**:
- **송신자 인증 없음**: 누가 메시지를 보냈는지 확인할 수 없음
- **데이터 암호화 없음**: 메시지 내용이 평문으로 전송됨
- **무결성 검증 없음**: CRC는 전송 오류만 검출하며, 악의적 변조는 탐지 불가
- **접근 제어 없음**: 버스에 물리적으로 연결되면 모든 메시지에 접근 가능

### 1. 데이터 프레임 위변조 공격

**공격 시나리오**:

공격자가 차량의 OBD-II 포트에 악성 장치를 연결하거나, 무선 통신을 통해 차량 내부 네트워크에 침투한 경우를 가정한다.

#### 1.1 공격 메커니즘

**CAN 버스의 취약점**:
- CAN 프레임에는 **"송신자 주소"가 존재하지 않음**
- 오직 **메시지 ID**만 존재하므로, 수신자는 "어느 ECU가 보냈는지" 알 수 없음
- 모든 ECU는 버스에 연결되면 **동등한 권한**으로 메시지를 전송할 수 있음

**공격 예시 1: 브레이크 조작**

```
정상 상황:
Brake ECU → CAN Bus → ID 0x220: [Brake Pedal Status = 80% 압력]

공격 상황:
Attacker Device → CAN Bus → ID 0x220: [Brake Pedal Status = 0% 압력]
   (운전자가 브레이크를 밟았지만, 공격자가 "밟지 않았다"는 위조 메시지를 전송)

결과:
- ABS ECU, ESC ECU는 위조된 메시지를 수신
- 브레이크 압력이 제대로 전달되지 않음
- 차량 제어 불가 상황 발생
```

**공격 예시 2: 속도계 조작**

```
Attacker Device → ID 0x1A0: [Vehicle Speed = 0 km/h]
   (실제로는 100km/h로 주행 중이지만, 계기판은 0km/h 표시)

결과:
- 운전자가 실제 속도를 인지하지 못함
- 크루즈 컨트롤, ADAS 시스템이 오동작
```

#### 1.2 공격의 심각성

| 공격 대상 ECU | 위조 가능한 메시지 | 결과 |
|--------------|-------------------|------|
| **브레이크 ECU** | 브레이크 페달 압력 신호 | 제동 불가, 추돌 사고 |
| **조향 ECU** | 조향각 센서 신호 | 차선 이탈, 충돌 |
| **엔진 ECU** | 스로틀 개도 신호 | 급가속, 엔진 손상 |
| **변속기 ECU** | 기어 위치 신호 | 비정상 변속, 사고 |
| **ADAS ECU** | 레이더/카메라 센서 데이터 | 자율주행 오동작 |

**왜 탐지가 어려운가?**

- CAN 프로토콜에는 **메시지 인증 코드(MAC)가 없음**
- 정상 ECU와 공격 장치가 보낸 메시지를 **프로토콜 레벨에서 구분 불가**
- 공격자가 정상 ECU보다 **높은 우선순위 ID**를 사용하면, 정상 메시지를 덮어쓸 수 있음

### 2. Bus-Off 공격 (Denial of Service)

**공격 목표**: 특정 ECU를 CAN 네트워크에서 강제로 제거하여 기능을 마비시킨다.

#### 2.1 공격 원리

CAN 프로토콜의 **에러 관리 메커니즘**을 악용한다.

**정상 동작 복습**:
- 송신 에러 발생 시 TEC(Transmit Error Counter) +8
- TEC > 127 → Error Passive 상태
- TEC > 255 → Bus-Off 상태 (네트워크 차단)

**공격 메커니즘**:

```
공격자의 전략:
1. 피해자 ECU가 전송하는 메시지의 ID를 파악 (예: Engine ECU의 0x100)
2. 피해자가 메시지 전송을 시작하면, 공격자도 동시에 전송 시작
3. Arbitration에서는 피해자가 승리하도록 놔둠 (ID를 복사하므로 충돌 없음)
4. 피해자가 Data Field를 전송하는 순간, 공격자는 **반대 비트**를 전송

예시:
Time t1: 피해자 Engine ECU가 Data Field 전송 중
   Bit 0: 피해자 = Recessive(1), 공격자 = Dominant(0)
   → 버스 상태 = Dominant(0) (Wired-AND 원리)
   
Time t2: 피해자는 버스를 확인
   "내가 1을 보냈는데 버스는 0이네? Bit Error 발생!"
   → Error Frame 전송
   → TEC += 8

Time t3: 공격자가 지속적으로 반복
   10ms 후: TEC = 8
   20ms 후: TEC = 16
   ...
   160ms 후: TEC = 128 → Error Passive
   320ms 후: TEC = 256 → Bus-Off!
```

#### 2.2 공격 실행 과정

**단계별 분석**:

| 시간 | 피해자 동작 | 공격자 동작 | TEC | 상태 |
|------|-----------|-----------|-----|------|
| 0ms | 메시지 전송 시작 | 대기 | 0 | Error Active |
| 10ms | Data = 10110101 전송 | Data = 01001010 전송 (반대) | 8 | Error Active |
| 20ms | 재전송 시도 | 다시 충돌 유발 | 16 | Error Active |
| 160ms | 16번째 충돌 | 계속 공격 | 128 | Error Passive |
| 320ms | 32번째 충돌 | 계속 공격 | 256 | **Bus-Off** |

**결과**:
- 피해자 ECU는 더 이상 CAN 버스에 메시지를 전송할 수 없음
- 해당 ECU의 기능이 완전히 마비됨
- 예: Engine ECU가 Bus-Off 상태가 되면, 엔진 제어 신호가 전달되지 않아 차량이 갑자기 멈출 수 있음

#### 2.3 공격의 치명성

**실제 공격 사례 (Miller & Valasek, 2015)**:
- Jeep Cherokee 원격 해킹 실험
- 무선 통신으로 차량 내부 네트워크 침투 후, Bus-Off 공격으로 브레이크 ECU 무력화
- 결과: 140만 대 리콜 사태

**공격 가능한 시나리오**:

```
시나리오 1: ADAS ECU 무력화
→ 자율주행 차량이 갑자기 수동 모드로 전환
→ 운전자가 대응하지 못하면 사고 발생

시나리오 2: ABS ECU 무력화
→ 급제동 시 바퀴 잠김, 미끄러짐 사고

시나리오 3: Airbag ECU 무력화
→ 충돌 시 에어백 전개 불가
```

### 3. 공격 탐지의 어려움

#### 3.1 프로토콜 레벨의 한계

**CAN 프레임 구조의 문제**:

```
정상 메시지: [SOF|ID:0x220|RTR|DLC:8|DATA:...][CRC|ACK|EOF]
위조 메시지: [SOF|ID:0x220|RTR|DLC:8|DATA:...][CRC|ACK|EOF]
                    ↑ 동일한 ID, 동일한 포맷
```

- **송신자 식별 불가**: 프레임에 송신자 정보가 없음
- **CRC 무용지물**: CRC는 전송 오류만 검출하며, 의도적 변조는 탐지 불가 (공격자가 올바른 CRC를 계산하여 전송)
- **타이밍 공격**: 공격자가 정상 ECU보다 먼저 전송하면, 정상 메시지는 Arbitration에서 패배

#### 3.2 물리적 접근의 용이성

**공격 벡터**:

1. **OBD-II 포트**
   - 차량 진단용 포트가 CAN 버스에 직접 연결됨
   - 물리적으로 접근 가능한 위치 (운전석 하단)
   - 공격자가 악성 장치를 연결하면 전체 네트워크 장악 가능

2. **무선 인터페이스**
   - 텔레매틱스 (V2X 통신)
   - 블루투스 (인포테인먼트 시스템)
   - Wi-Fi (무선 OTA 업데이트)
   - 취약점 발견 시, 원격으로 차량 네트워크 침투 가능

3. **내부자 공격**
   - 정비소에서 악성 펌웨어 설치
   - 애프터마켓 장치 (블랙박스, 내비게이션) 통한 침투

#### 3.3 탐지 회피 기법

**공격자의 은폐 전략**:

```
기법 1: 저빈도 공격
- 1시간에 1~2회만 위조 메시지 전송
- 정상 트래픽에 묻혀 탐지 어려움

기법 2: 시간차 공격
- 정상 ECU의 전송 주기를 학습 (예: 10ms마다 전송)
- 정상 메시지 직후 0.1ms 후에 위조 메시지 전송
- 수신 ECU는 두 번째 메시지를 정상으로 인식

기법 3: 혼합 공격
- 정상 메시지 99개 + 위조 메시지 1개
- 통계적 이상 탐지를 우회
```

**왜 기존 보안 기술이 작동하지 않는가?**

| 보안 기술 | 일반 네트워크 | CAN 네트워크 |
|----------|-------------|-------------|
| **방화벽** | 송신자 IP 기반 차단 가능 | 송신자 정보 없음 → 차단 불가 |
| **암호화** | TLS/SSL로 데이터 보호 | 실시간성 요구로 암호화 오버헤드 감당 불가 |
| **디지털 서명** | PKI 기반 인증 | 짧은 프레임(8바이트)에 서명 삽입 공간 없음 |
| **IDS** | 패킷 분석으로 공격 탐지 | 정상/공격 메시지 구분 어려움 |

---

## CAN 통신 보안 대책

CAN 프로토콜의 설계상 보안 취약점을 완전히 제거하는 것은 불가능하다. 따라서 **탐지(Detection)**와 **완화(Mitigation)** 중심의 방어 전략이 필요하다.

### 1. 침입 탐지 시스템 (Intrusion Detection System, IDS)

**IDS의 목표**: 이상 징후를 빠르게 감지하여 **경고**하거나 **격리** 조치를 수행한다.

#### 1.1 전위차 기반 탐지 (Voltage-based Fingerprinting)

**원리**: 각 ECU는 고유한 **전기적 특성(Fingerprint)**을 가진다.

**전기적 특성의 차이**:

```
ECU마다 다른 요소:
- Transceiver 칩의 제조사 (Texas Instruments vs Infineon vs NXP)
- 배선 길이 (Stub length)
- 접지 임피던스
- 전원 공급 품질

결과: CAN_H, CAN_L의 전압 파형이 미세하게 다름
```

**탐지 메커니즘**:

```
학습 단계 (Training Phase):
1. 차량 출고 시, 각 ECU의 전압 파형을 측정
   ECU 1 (Engine): CAN_H 상승 시간 = 1.2μs, 오버슈트 = 0.3V
   ECU 2 (Brake):  CAN_H 상승 시간 = 1.5μs, 오버슈트 = 0.2V
   ...

2. 각 ECU-ID 쌍의 Fingerprint를 데이터베이스에 저장
   ID 0x100 → ECU 1의 전압 특성
   ID 0x220 → ECU 2의 전압 특성

운영 단계 (Detection Phase):
1. 실시간으로 CAN 버스의 전압 파형 모니터링
2. 메시지 ID와 전압 특성을 비교
   수신 메시지: ID 0x100, 전압 특성 = ECU 2와 유사
   → 경고: "ID 0x100은 ECU 1만 보낼 수 있는데, ECU 2의 특성이 감지됨!"

3. 위조 메시지로 판단 → 해당 메시지 폐기 또는 경고 전송
```

**장점**:
- **하드웨어 레벨 인증**: 소프트웨어 조작으로 우회 불가
- **실시간 탐지 가능**: 전압 측정은 매우 빠름 (마이크로초 단위)

**단점**:
- **환경 변화 영향**: 온도, 배터리 전압 변화에 따라 전압 특성이 변할 수 있음
- **비용**: 고정밀 ADC(Analog-to-Digital Converter)가 필요하여 추가 비용 발생
- **오탐 가능성**: 정상 ECU를 교체하면 (예: 정비소에서 부품 교체) 다른 전압 특성으로 인해 오탐 발생

#### 1.2 전송 주기 기반 탐지 (Timing-based Anomaly Detection)

**원리**: 각 ECU는 **고정된 주기**로 메시지를 전송한다.

**정상 전송 패턴**:

```
Engine ECU → ID 0x100: 엔진 RPM
- 전송 주기: 10ms (100Hz)
- 타임스탬프: 0ms, 10ms, 20ms, 30ms, ...

Brake ECU → ID 0x220: 브레이크 압력
- 전송 주기: 20ms (50Hz)
- 타임스탬프: 0ms, 20ms, 40ms, 60ms, ...
```

**탐지 메커니즘**:

```
학습 단계:
1. 각 메시지 ID의 전송 주기를 통계적으로 분석
   ID 0x100: 평균 10.0ms, 표준편차 0.1ms
   ID 0x220: 평균 20.0ms, 표준편차 0.2ms

2. 허용 오차 범위 설정
   ID 0x100: 9.5ms ~ 10.5ms 허용

탐지 단계:
Case 1: 주기 이탈
   수신: ID 0x100이 15ms 후에 도착
   → 경고: "비정상적인 전송 주기 감지"

Case 2: 비정상적인 burst
   수신: ID 0x100이 1ms 간격으로 10번 연속 수신
   → 경고: "DoS 공격 의심"

Case 3: 전송 누락
   수신: ID 0x100이 30ms 동안 수신되지 않음
   → 경고: "Bus-Off 공격 또는 ECU 고장 의심"
```

**구현 예시 (C 코드)**:

```c
#define MAX_IDS 256
#define WINDOW_SIZE 10

typedef struct {
    uint32_t id;
    uint32_t last_timestamp;    // 마지막 수신 시간 (ms)
    uint32_t avg_period;         // 평균 주기 (ms)
    uint32_t std_deviation;      // 표준편차 (ms)
    uint8_t  alert_threshold;    // 경고 임계값 (연속 이상 횟수)
    uint8_t  violation_count;    // 현재 위반 횟수
} TimingProfile;

TimingProfile profiles[MAX_IDS];

void check_timing_anomaly(uint32_t id, uint32_t current_time) {
    TimingProfile *prof = &profiles[id];
    
    if (prof->last_timestamp == 0) {
        // 첫 메시지, 학습 시작
        prof->last_timestamp = current_time;
        return;
    }
    
    uint32_t period = current_time - prof->last_timestamp;
    
    // 허용 범위 계산 (평균 ± 3σ)
    uint32_t lower_bound = prof->avg_period - 3 * prof->std_deviation;
    uint32_t upper_bound = prof->avg_period + 3 * prof->std_deviation;
    
    if (period < lower_bound || period > upper_bound) {
        prof->violation_count++;
        
        if (prof->violation_count >= prof->alert_threshold) {
            // 경고 발생
            send_alert(TIMING_ANOMALY, id, period);
            
            // 격리 조치 (옵션)
            block_message_id(id);
        }
    } else {
        // 정상 범위, 카운터 리셋
        prof->violation_count = 0;
    }
    
    prof->last_timestamp = current_time;
}
```

**장점**:
- **소프트웨어만으로 구현 가능**: 추가 하드웨어 불필요
- **낮은 오탐률**: 통계적 기법으로 노이즈 제거
- **DoS 공격 탐지 효과적**: Bus-Off 공격의 반복적 패턴을 빠르게 감지

**단점**:
- **적응형 공격에 취약**: 공격자가 정상 주기를 학습하여 모방하면 탐지 어려움
- **이벤트 기반 메시지 탐지 불가**: 주기가 불규칙한 메시지 (예: 도어 잠금)는 적용 어려움

#### 1.3 IDS의 한계와 과제

**IDS로 할 수 있는 것**:
- 공격 **탐지** (Detection)
- 이상 메시지 **격리** (Isolation)
- 운전자 또는 서버에 **경고** (Alert)

**IDS로 할 수 없는 것**:
- 공격 **차단** (Prevention) - CAN은 브로드캐스트 방식이므로 차단 불가
- 손상된 ECU **복구** - 공격자가 이미 ECU 펌웨어를 장악했다면 무력화

**오탐 (False Positive) 문제**:
- 정상 상황을 공격으로 오인하면, 중요한 ECU 기능이 차단될 수 있음
- 예: Engine ECU를 오탐으로 차단하면, 주행 중 엔진이 꺼질 수 있음

**실무적 과제**:
- **실시간성**: IDS가 메시지 처리 지연을 유발하면 안 됨 (1ms 이내 처리 필요)
- **자원 제약**: 차량용 ECU는 저성능 MCU (예: ARM Cortex-M4)이므로, 복잡한 머신러닝 알고리즘 적용 어려움
- **표준화 부재**: 각 제조사마다 다른 IDS 방식 적용, 상호 호환성 없음

### 2. ECU 인증 (Message Authentication)

**목표**: 각 메시지에 **디지털 서명**을 추가하여, 수신자가 송신자를 검증할 수 있도록 한다.

#### 2.1 HMAC 기반 인증

**HMAC (Hash-based Message Authentication Code)**:
- 송신자와 수신자가 **공유 비밀 키(Shared Secret Key)**를 보유
- 송신자는 메시지에 HMAC을 추가하여 전송
- 수신자는 HMAC을 검증하여 위조 여부 판단

**동작 원리**:

```
사전 준비 (Key Distribution):
1. 차량 제조 시, 각 ECU에 고유 키(Key) 할당
   Engine ECU: K1 = 0x3A7F2B...
   Brake ECU:  K2 = 0x9C4E1D...

2. 통신하는 ECU 쌍마다 키를 공유
   Engine ↔ Transmission: 공유 키 K12
   Brake ↔ ABS:           공유 키 K23

메시지 전송 (Sender):
1. Engine ECU가 메시지 준비
   Message = [ID:0x100 | Data: RPM=3000]

2. HMAC 계산
   MAC = HMAC-SHA256(K1, Message)
   MAC = 0xA3B9... (32 bytes)

3. MAC을 메시지에 추가 (문제: CAN은 8바이트만 전송 가능!)
   해결책 1: MAC을 여러 프레임으로 분할 전송
   해결책 2: Truncated MAC 사용 (예: 4바이트만 전송)

메시지 수신 (Receiver):
1. Transmission ECU가 메시지 수신
   Received = [ID:0x100 | Data: RPM=3000 | MAC: 0xA3B9...]

2. HMAC 재계산
   Expected_MAC = HMAC-SHA256(K12, Message)

3. 비교
   if (Received_MAC == Expected_MAC):
       "인증 성공, 정상 메시지"
   else:
       "인증 실패, 위조된 메시지 → 폐기"
```

**구현 예시 (Pseudocode)**:

```c
// 송신자 (Engine ECU)
void send_authenticated_message(uint32_t id, uint8_t *data, uint8_t len) {
    uint8_t message[64];
    uint8_t mac[32];
    
    // 1. 메시지 구성
    memcpy(message, &id, 4);
    memcpy(message + 4, data, len);
    
    // 2. HMAC 계산
    hmac_sha256(shared_key, message, len + 4, mac);
    
    // 3. Truncated MAC (4바이트만 사용)
    uint8_t short_mac[4];
    memcpy(short_mac, mac, 4);
    
    // 4. 메시지 전송 (Data + MAC)
    send_can_frame(id, data, len);
    send_can_frame(id + 1, short_mac, 4);  // MAC을 별도 프레임으로 전송
}

// 수신자 (Transmission ECU)
bool verify_authenticated_message(uint32_t id, uint8_t *data, uint8_t len, uint8_t *received_mac) {
    uint8_t message[64];
    uint8_t computed_mac[32];
    
    // 1. 메시지 재구성
    memcpy(message, &id, 4);
    memcpy(message + 4, data, len);
    
    // 2. HMAC 재계산
    hmac_sha256(shared_key, message, len + 4, computed_mac);
    
    // 3. 비교 (처음 4바이트만)
    if (memcmp(received_mac, computed_mac, 4) == 0) {
        return true;  // 인증 성공
    } else {
        log_security_event(AUTH_FAILURE, id);
        return false;  // 인증 실패
    }
}
```

#### 2.2 구현상의 문제점

**1. 키 분배 (Key Distribution) 문제**

```
과제:
- 100개 이상의 ECU에 어떻게 안전하게 키를 배포할 것인가?
- 키를 어디에 저장할 것인가? (Flash 메모리는 읽기 가능)
- 키가 노출되면 어떻게 업데이트할 것인가?

현재 접근법:
- HSM (Hardware Security Module) 사용: 키를 암호화된 하드웨어에 저장
- Secure Boot: ECU 부팅 시 펌웨어 무결성 검증
- 문제: 추가 비용 (HSM 칩 $5~20), 기존 차량 적용 불가
```

**2. HMAC 전송 방식 문제**

```
CAN 프레임 크기 제약:
- 기본 CAN: 최대 8바이트 데이터
- 표준 HMAC-SHA256: 32바이트 출력
- 딜레마: HMAC을 어떻게 8바이트 안에 넣을 것인가?

해결책과 문제점:
┌─────────────────────────────────────────────────────────────┐
│ 방법 1: Truncated MAC (4바이트만 사용)                          
│  - 장점: 추가 프레임 불필요                                      
│  - 단점: 보안 강도 감소 (2^32 = 42억 경우의 수, Brute Force 가능)   
├─────────────────────────────────────────────────────────────┤
│ 방법 2: 별도 프레임으로 전송                                  
│  - 장점: 전체 32바이트 MAC 사용 가능                        
│  - 단점: 전송 지연 증가 (원본 + MAC 프레임 = 2배 전송 시간)    
├─────────────────────────────────────────────────────────────┤
│ 방법 3: Group Authentication (여러 메시지를 묶어서 인증)      
│  - 장점: 오버헤드 감소                                        
│  - 단점: 실시간성 저하, 구현 복잡도 증가                       
└─────────────────────────────────────────────────────────────┘
```

**3. 성능 오버헤드 문제**

```
HMAC-SHA256 연산 시간:
- ARM Cortex-M4 (80MHz): 약 1~2ms
- 문제: CAN 메시지는 10ms 주기로 전송되므로, CPU의 10~20% 사용

영향:
- ECU의 주요 기능 (엔진 제어, 브레이크 제어)이 지연될 수 있음
- 배터리 소모 증가 (전기차의 경우 주행거리 감소)

해결책:
- 하드웨어 암호화 가속기 (Crypto Accelerator) 사용
  → ARM TrustZone, AUTOSAR Crypto Stack
- 문제: 추가 비용, 기존 ECU 교체 필요
```

**4. Replay Attack 문제**

```
공격 시나리오:
1. 공격자가 정상 메시지를 녹화
   Time 10:00: Engine ECU → [ID:0x100 | RPM=3000 | MAC:0xA3B9...]

2. 나중에 동일한 메시지를 재전송 (Replay)
   Time 10:05: Attacker → [ID:0x100 | RPM=3000 | MAC:0xA3B9...]
   (실제로는 RPM=4000이지만, 과거 메시지를 재전송하여 속임)

3. 수신자는 MAC이 유효하므로 정상 메시지로 인식

해결책: Freshness Value (Timestamp, Counter) 추가
- 각 메시지에 순차 번호(Nonce)를 포함
  Message = [ID | Data | Counter | MAC]
- 수신자는 Counter가 증가하는지 확인
- 문제: 8바이트 데이터에 Counter까지 추가하면 페이로드 감소
```

**5. CAN 표준 호환성 문제**

```
CAN 프로토콜 수정 불가:
- CAN 2.0 표준은 변경할 수 없음 (레거시 시스템 호환성)
- AUTOSAR, CANopen, J1939 등 상위 프로토콜과 충돌 가능

해결책: 응용 계층(Application Layer)에서 인증 구현
- 예: AUTOSAR SecOC (Secure Onboard Communication)
- 문제: 모든 ECU 펌웨어 업데이트 필요, 기존 차량 적용 불가
```

#### 2.3 업계 표준 및 진행 상황

**AUTOSAR SecOC (Secure Onboard Communication)**:

```
AUTOSAR 4.3 이상에서 지원하는 보안 통신 프레임워크

구조:
┌──────────────────────────────────────────────┐
│ Application Layer                             
│  - 실제 데이터 (RPM, 속도 등)                  
├──────────────────────────────────────────────┤
│ SecOC Layer                                   
│  - Freshness Value 추가 (Timestamp/Counter)   
│  - MAC 계산 (CMAC-AES128)                     
│  - Authentic PDU 생성                          
├──────────────────────────────────────────────┤
│ CAN Transport Layer                           
│  - CAN 프레임으로 변환                         
└──────────────────────────────────────────────┘

장점:
- 표준화된 구현 (벤더 간 호환성)
- CMAC-AES128 사용 (HMAC보다 빠름)
- Freshness Value로 Replay 공격 방어

단점:
- AUTOSAR 지원 ECU만 적용 가능
- 추가 메모리 필요 (약 50~100KB)
- 성능 오버헤드 (약 5~10% CPU 사용)
```

**산업계 현황 (2025년 기준)**:

| 제조사 | 적용 현황 | 비고 |
|--------|----------|------|
| **BMW** | 일부 고급 차량에 SecOC 적용 | 7시리즈, iX 등 |
| **Tesla** | 자체 암호화 프로토콜 사용 | 세부사항 비공개 |
| **Mercedes-Benz** | 2023년 이후 신차 SecOC 적용 | EQS, S-Class |
| **Volkswagen** | 파일럿 프로젝트 진행 중 | ID.4, ID.5 일부 모델 |
| **기타 대부분** | 연구 단계, 양산 적용 미미 | 비용 및 기술적 과제 |

### 3. 차세대 보안 통신: CAN-FD + Automotive Ethernet

**근본적 해결책**: CAN을 대체하는 새로운 프로토콜 도입

```
CAN-FD (CAN with Flexible Data-rate):
- 데이터 필드: 최대 64바이트 (기존 8바이트 대비 8배)
- 전송 속도: 최대 5Mbps (기존 1Mbps 대비 5배)
- 장점: HMAC 전체를 포함할 공간 확보
- 단점: 기존 CAN과 호환 불가, 전체 ECU 교체 필요

Automotive Ethernet:
- 속도: 100Mbps ~ 10Gbps
- 보안: TLS/DTLS 적용 가능
- 적용: ADAS, 인포테인먼트 등 대역폭이 필요한 시스템
- 한계: 실시간 제어에는 여전히 CAN 사용 (비용 및 레거시 호환성)
```

### 4. 결론: 완벽한 해결책은 없다

**2025년 기준, CAN 보안은 여전히 미해결 과제이다.**

**현실적 접근법**:

```
단기 대책 (현재 적용 가능):
1. 물리적 보안 강화
   - OBD-II 포트 잠금 장치
   - 무선 인터페이스 침입 탐지 (IDS)

2. 네트워크 분리 (Segmentation)
   - 안전 중요 시스템 (브레이크, 조향)을 별도 CAN 버스에 격리
   - Gateway ECU로 트래픽 필터링

3. 펌웨어 무결성 검증
   - Secure Boot으로 위변조된 펌웨어 차단
   - OTA 업데이트 시 코드 서명 검증

중장기 대책 (5~10년 후):
1. CAN-FD + SecOC 전면 적용
2. Automotive Ethernet 비중 확대
3. 양자 암호 통신 (Post-Quantum Cryptography)
   - 양자컴퓨터 공격 대비
```

**산업계가 직면한 딜레마**:

```
┌─────────────────────────────────────────────────────────┐
│ "보안 vs 비용 vs 호환성"의 트레이드오프                   
├─────────────────────────────────────────────────────────┤
│ 보안 강화 → 추가 비용 → 차량 가격 상승 → 경쟁력 하락      
│ 신기술 도입 → 기존 차량 적용 불가 → 리콜 또는 방치        
│ 표준 부재 → 제조사별 파편화 → 상호 호환성 문제            
└─────────────────────────────────────────────────────────┘
```

**연구 과제 (Academic & Industry)**:

1. **경량 암호 (Lightweight Cryptography)**
   - 저전력 MCU에서 실행 가능한 암호 알고리즘 개발
   - 목표: 0.1ms 이내 MAC 계산

2. **AI 기반 이상 탐지**
   - 머신러닝으로 공격 패턴 학습
   - 문제: 학습 데이터 부족, 오탐률 높음

3. **블록체인 기반 키 관리**
   - 분산 원장으로 키 분배 및 업데이트 관리
   - 문제: 실시간성, 확장성 과제

4. **물리적 비복제 함수 (PUF, Physical Unclonable Function)**
   - 하드웨어 고유 특성을 키로 사용
   - 장점: 키 저장 불필요, 복제 불가
   - 문제: 환경 변화에 민감, 표준화 미비

**출처**: 
- AUTOSAR Specification 4.4.0 - Secure Onboard Communication (SecOC)
- ISO/SAE 21434:2021 - Road vehicles — Cybersecurity engineering
- Miller, C., & Valasek, C. (2015). Remote Exploitation of an Unaltered Passenger Vehicle
- CAN in Automation (CiA) - Security Guidelines
- https://mokpo.tistory.com/857
