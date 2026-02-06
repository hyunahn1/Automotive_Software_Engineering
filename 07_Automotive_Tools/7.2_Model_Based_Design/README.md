# 7.2 Model-Based Design (MBD)

Model-Based Design (MBD) is the industry-standard approach for developing automotive control systems, enabling graphical modeling, simulation, and automatic code generation.

## 📋 Contents

### 1. MATLAB/Simulink/Stateflow

#### MATLAB
- **Purpose**: Computation, data analysis, algorithm prototyping
- **Key Features**:
  - Matrix operations
  - Signal processing toolbox
  - Optimization toolbox
  - Scripting for automation
  - Data visualization

#### Simulink
- **Purpose**: Graphical block diagram modeling for dynamic systems
- **Key Features**:
  - Drag-and-drop blocks
  - Continuous and discrete-time systems
  - Multi-domain simulation (mechanical, electrical, hydraulic)
  - Libraries for automotive functions
  - Fixed-point modeling

#### Stateflow
- **Purpose**: State machine and flow chart modeling
- **Key Features**:
  - Graphical state machines (Mealy, Moore)
  - Parallel states
  - Event-driven logic
  - Truth tables
  - Integration with Simulink

### 2. Code Generation (Embedded Coder, TargetLink)

#### Embedded Coder (MathWorks)
- **Purpose**: Generate production C/C++ code from Simulink models
- **Key Features**:
  - MISRA-C compliant code
  - Optimized for embedded targets
  - Traceability (model ↔ code)
  - AUTOSAR code generation
  - Fixed-point and floating-point support

#### TargetLink (dSPACE)
- **Purpose**: Production code generation for automotive ECUs
- **Key Features**:
  - ISO 26262 certified (up to ASIL-D)
  - Highly optimized code (hand-coded quality)
  - AUTOSAR integration
  - Multi-rate support
  - RAM/ROM optimization

#### Code Generation Workflow
```
Simulink Model → [Code Generation] → C Code → Compile → Flash to ECU
                  (Embedded Coder)
```

**Example Generated Code:**
```c
/* Generated from Simulink model: PID_Controller */
void PID_Controller_step(void)
{
    real_T rtb_Sum;
    real_T rtb_IntegralGain;
    
    /* Sum: '<Root>/Sum' */
    rtb_Sum = PID_U.reference - PID_U.measurement;
    
    /* Gain: '<S1>/Proportional Gain' */
    PID_Y.output = PID_P.Kp * rtb_Sum;
    
    /* Gain: '<S1>/Integral Gain' */
    rtb_IntegralGain = PID_P.Ki * rtb_Sum;
    
    /* DiscreteIntegrator: '<S1>/Integrator' */
    PID_Y.output += PID_DW.Integrator_DSTATE;
    
    /* Update: '<S1>/Integrator' */
    PID_DW.Integrator_DSTATE += rtb_IntegralGain * 0.01;  // 10ms sample time
}
```

### 3. MIL/SIL/PIL/HIL Testing

Different testing stages in Model-Based Design workflow.

#### MIL (Model-in-the-Loop)
- **What**: Test Simulink model in simulation
- **When**: Early development, algorithm validation
- **Environment**: MATLAB/Simulink
- **Advantages**: Fast iteration, easy debugging
- **Example**: Test engine control model with virtual engine

#### SIL (Software-in-the-Loop)
- **What**: Test generated C code in simulation
- **When**: After code generation, verify code correctness
- **Environment**: PC with compiled C code
- **Advantages**: Verify code generation, bit-exact comparison with model
- **Example**: Compare MIL and SIL results (should match exactly)

#### PIL (Processor-in-the-Loop)
- **What**: Test generated code on target processor
- **When**: After SIL, verify target-specific behavior
- **Environment**: Target MCU connected to PC
- **Advantages**: Test on actual processor, verify fixed-point behavior
- **Example**: Run code on Infineon AURIX, verify timing

#### HIL (Hardware-in-the-Loop)
- **What**: Test complete ECU with real hardware
- **When**: Integration testing, final validation
- **Environment**: HIL rig with real-time simulation of vehicle/environment
- **Advantages**: Test with real ECU, simulate fault conditions
- **Example**: Test brake ECU with simulated wheel speed sensors

```
Development Flow:

Requirements → Model (Simulink) → [MIL Test] → Pass
                                      ↓
                              Code Generation
                                      ↓
                         Generated C Code → [SIL Test] → Pass
                                      ↓
                              Compile for Target
                                      ↓
                         Binary on Target → [PIL Test] → Pass
                                      ↓
                            Flash to Real ECU
                                      ↓
                      ECU in HIL Rig → [HIL Test] → Pass → Release
```

#### HIL Test Setup
```
┌─────────────────────────────────┐
│   Real-Time Simulator           │
│   (dSPACE, Vector, NI)          │
│                                 │
│  - Engine Model                 │
│  - Vehicle Dynamics             │
│  - Sensor Models                │
│  - Actuator Models              │
└────────┬─────────────┬──────────┘
         │             │
    Sensors I/O   Actuators I/O
         │             │
    ┌────▼─────────────▼─────┐
    │   ECU Under Test       │
    │   (Real Hardware)      │
    └────────────────────────┘
```

#### Example MIL Test
```matlab
% MIL Test: PID Controller
reference = 100;
measurement = 0;

% Simulate for 10 seconds
sim_time = 0:0.01:10;
output = zeros(size(sim_time));

for i = 1:length(sim_time)
    % Call Simulink model
    PID_U.reference = reference;
    PID_U.measurement = measurement;
    
    PID_Controller_step();
    
    output(i) = PID_Y.output;
    
    % Simple plant model
    measurement = measurement + output(i) * 0.01;
end

% Verify: Should reach reference within 2 seconds
assert(abs(measurement - reference) < 1);
plot(sim_time, output);
```

#### Example HIL Test Scenario
```
Test Case: Emergency Braking

1. Initialize vehicle speed: 100 km/h
2. Simulate obstacle detection (radar signal)
3. Verify: ECU sends brake request within 100 ms
4. Apply brake response in simulation
5. Verify: Vehicle decelerates at > 6 m/s²
6. Verify: Vehicle stops before obstacle
7. Check: No DTC (Diagnostic Trouble Code) set

Pass/Fail: All steps passed
```

## 🔑 Key Concepts

- **MBD**: Model-Based Design approach
- **Simulink**: Graphical block diagram modeling
- **Stateflow**: State machine modeling
- **Code Generation**: Automatic C/C++ code from models
- **MIL**: Model-in-the-Loop testing (model simulation)
- **SIL**: Software-in-the-Loop (generated code simulation)
- **PIL**: Processor-in-the-Loop (code on target processor)
- **HIL**: Hardware-in-the-Loop (ECU with simulated environment)

## 💡 Practical Example

```matlab
% Example: Engine Speed Controller in Simulink

% Model structure:
% [Reference RPM] ─→ [Sum] ─→ [PID] ─→ [Throttle] ─→ [Engine] ─→ [Actual RPM]
%                      ↑                                  │
%                      └──────────────────────────────────┘ (Feedback)

% After modeling in Simulink, generate code:
slbuild('EngineController');  % Generate C code

% Run SIL test:
set_param('EngineController', 'SimulationMode', 'software-in-the-loop');
sim('EngineController');

% Compare MIL vs SIL results:
assert(all(abs(MIL_output - SIL_output) < 1e-6));  % Bit-exact match

% Deploy to HIL:
% 1. Flash generated code to ECU
% 2. Connect ECU to HIL rig
% 3. Run automated test suite
% 4. Generate test report
```

## 📚 References

- [MATLAB/Simulink Documentation](https://www.mathworks.com/products/simulink.html)
- [Embedded Coder User Guide](https://www.mathworks.com/products/embedded-coder.html)
- [dSPACE TargetLink](https://www.dspace.com/en/pub/home/products/sw/pcgs/targetli.cfm)
- ISO 26262 Part 6 (Software Development)
- MISRA C Guidelines

## 🎯 Study Goals

- [ ] Create Simulink models for control systems
- [ ] Design state machines in Stateflow
- [ ] Generate C code with Embedded Coder
- [ ] Run MIL and SIL tests
- [ ] Compare MIL/SIL results for verification
- [ ] Understand HIL test setup and execution
- [ ] Ensure ISO 26262 compliance for code generation
