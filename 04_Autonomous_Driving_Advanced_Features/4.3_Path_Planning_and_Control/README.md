# 4.3 Path Planning and Control

Path planning and control enable autonomous vehicles to navigate safely from origin to destination while avoiding obstacles.

## 📋 Contents

### 1. Global vs Local Planning

#### Global Planning (Route Planning)
- Plan route from A to B using road network
- Algorithms: Dijkstra, A*, D* Lite
- Input: HD map, start/goal positions
- Output: Sequence of road segments
- Update frequency: When route changes

#### Local Planning (Motion Planning)
- Plan trajectory in local environment
- Avoid dynamic obstacles (vehicles, pedestrians)
- Algorithms: RRT*, Lattice planner, Hybrid A*
- Input: Global route, current state, obstacles
- Output: Trajectory (positions, velocities, time)
- Update frequency: 10-20 Hz

### 2. Trajectory Generation (Polynomial, Bezier)

#### Polynomial Trajectories
- Quintic (5th order) polynomials for smooth trajectories
- Boundary conditions: Position, velocity, acceleration
- Minimize jerk for passenger comfort

```c
/* Quintic polynomial trajectory */
float QuinticPolynomial(float t, float t_end, 
                         float x0, float v0, float a0,
                         float x1, float v1, float a1)
{
    // Coefficients a0...a5
    // x(t) = a0 + a1*t + a2*t^2 + a3*t^3 + a4*t^4 + a5*t^5
    // Solve for coefficients given boundary conditions
    // ...
    return x_t;
}
```

#### Bezier Curves
- Smooth curves defined by control points
- Used for lane change, merging trajectories
- Easy to modify shape by adjusting control points

### 3. Vehicle Control (ACC, LKA, AEB)

#### Adaptive Cruise Control (ACC)
- Maintain set speed or follow lead vehicle
- Control longitudinal acceleration
- Time gap: 1-3 seconds behind lead vehicle

```c
void ACC_Control(void)
{
    float distance = GetLeadVehicleDistance();
    float rel_velocity = GetRelativeVelocity();
    float desired_gap = TIME_GAP * ego_velocity;
    
    float error = distance - desired_gap;
    float accel_cmd = Kp * error + Kd * rel_velocity;
    
    ApplyAcceleration(accel_cmd);
}
```

#### Lane Keep Assist (LKA)
- Keep vehicle centered in lane
- Control steering angle
- Vision-based lane detection

```c
void LKA_Control(void)
{
    float lateral_offset = GetLateralOffset();    // Distance from lane center
    float heading_error = GetHeadingError();      // Angle to lane
    
    float steering_cmd = Kp_lat * lateral_offset + Kd_lat * heading_error;
    
    ApplySteeringAngle(steering_cmd);
}
```

#### Automatic Emergency Braking (AEB)
- Detect imminent collision
- Apply full braking if driver doesn't react
- Time-to-Collision (TTC) < threshold

```c
void AEB_Control(void)
{
    float distance = GetObjectDistance();
    float rel_velocity = GetRelativeVelocity();
    
    if (rel_velocity < 0)  // Approaching
    {
        float TTC = distance / (-rel_velocity);
        
        if (TTC < TTC_THRESHOLD && !BrakeApplied())
        {
            ApplyEmergencyBraking();
        }
    }
}
```

### 4. Lateral/Longitudinal Control (MPC, PID)

#### PID Control
- **Proportional**: Error correction
- **Integral**: Eliminate steady-state error
- **Derivative**: Damping, reduce overshoot
- Simple, widely used for ACC and LKA

#### Model Predictive Control (MPC)
- Optimal control over prediction horizon
- Considers vehicle dynamics model
- Handles constraints (steering limits, acceleration limits)
- Used in advanced autonomous driving systems

```
MPC Optimization:
  Minimize: ∑(error² + control_effort²)
  Subject to: Vehicle dynamics constraints
              Actuator limits
              Obstacle avoidance
```

#### Stanley Controller (Lateral Control)
- Used for path following
- Combines cross-track error and heading error

```c
float StanleyController(float cross_track_error, float heading_error, float velocity)
{
    float k = 0.5;  // Gain
    float steering = heading_error + atan2(k * cross_track_error, velocity);
    return steering;
}
```

#### Pure Pursuit Controller (Lateral Control)
- Geometric path following
- Look ahead distance proportional to speed

## 🔑 Key Concepts

- **Global Planning**: Route planning on road network
- **Local Planning**: Obstacle avoidance and trajectory generation
- **ACC**: Adaptive Cruise Control (longitudinal)
- **LKA**: Lane Keep Assist (lateral)
- **AEB**: Automatic Emergency Braking
- **MPC**: Model Predictive Control (optimal control)

## 💡 Practical Example

```c
/* Combined lateral and longitudinal control */
void VehicleControl(void)
{
    // Get current state
    float position = GetPosition();
    float velocity = GetVelocity();
    float yaw = GetYawAngle();
    
    // Get reference trajectory
    Trajectory ref_traj = GetReferenceTrajectory();
    
    // Lateral control (PID for simplicity)
    float lateral_error = CalculateLateralError(position, yaw, ref_traj);
    float heading_error = CalculateHeadingError(yaw, ref_traj);
    float steering = Kp_lat * lateral_error + Kd_lat * heading_error;
    
    // Longitudinal control
    float target_velocity = ref_traj.velocity;
    float velocity_error = target_velocity - velocity;
    float acceleration = Kp_lon * velocity_error;
    
    // Apply commands
    ApplySteering(steering);
    ApplyAcceleration(acceleration);
}
```

## 📚 References

- Rajamani, Rajesh. "Vehicle Dynamics and Control"
- Paden et al. "A Survey of Motion Planning and Control Techniques for Self-Driving Urban Vehicles"
- Werling et al. "Optimal Trajectory Generation for Dynamic Street Scenarios"
- SAE J3016 (Levels of Automation)

## 🎯 Study Goals

- [ ] Implement A* global path planning
- [ ] Generate smooth trajectories using polynomials
- [ ] Design PID controllers for ACC and LKA
- [ ] Understand MPC formulation
- [ ] Test controllers in simulation (CARLA, LGSVL)
