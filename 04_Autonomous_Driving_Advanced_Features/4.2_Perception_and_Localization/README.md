# 4.2 Perception and Localization

Perception and localization are critical for autonomous vehicles to understand their environment and determine their precise position.

## 📋 Contents

### 1. Sensor Fusion (Kalman Filter for Vehicle State)

**Sensor fusion** combines data from multiple sensors to achieve more accurate and robust perception than any single sensor alone.

#### Kalman Filter Basics
- Optimal estimator for linear systems with Gaussian noise
- **Prediction step**: Project state forward in time
- **Update step**: Incorporate new measurement
- Widely used for tracking objects and vehicle state estimation

#### Extended Kalman Filter (EKF)
- Handles nonlinear systems (vehicle dynamics, sensor models)
- Linearizes around current estimate
- Used for vehicle state estimation, object tracking

#### Unscented Kalman Filter (UKF)
- Better handling of nonlinearities than EKF
- Uses sigma points instead of linearization
- More accurate but computationally expensive

#### Multi-Sensor Fusion Architecture
```
LIDAR → Object Detection → ──┐
RADAR → Target Tracking → ───┤
Camera → Detection/Class → ──┼→ [Fusion Engine] → Fused Object List
IMU → Vehicle State → ────────┤   (Kalman Filter)
GPS → Position → ─────────────┘
```

### 2. SLAM (Simultaneous Localization and Mapping)

**SLAM** solves the problem of building a map while simultaneously localizing the vehicle within that map.

#### SLAM Approaches
- **Visual SLAM (vSLAM)**: Using cameras (e.g., ORB-SLAM, LSD-SLAM)
- **LIDAR SLAM**: Using LIDAR point clouds (e.g., LOAM, Cartographer)
- **Multi-Sensor SLAM**: Combining LIDAR, camera, IMU, GPS

#### Key Algorithms
- **Particle Filter**: Monte Carlo localization
- **Graph-based SLAM**: Optimize pose graph
- **Loop Closure**: Recognize previously visited locations to reduce drift

### 3. HD Map Integration

**HD (High-Definition) Maps** provide centimeter-level accurate road information.

#### HD Map Layers
- Road geometry (lanes, boundaries)
- Traffic signs and signals
- Road markings (crosswalks, stop lines)
- 3D features (poles, buildings) for localization
- Semantic information (speed limits, road types)

#### Localization with HD Maps
- Match sensor data (LIDAR features) to HD map
- Achieve lane-level accuracy (5-10 cm)
- Reduce dependence on GPS (which has 1-5m error)

### 4. Object Detection (YOLO, PointPillars)

**Object detection** identifies and classifies objects in sensor data.

#### Camera-Based Detection
- **YOLO (You Only Look Once)**: Real-time object detection
- **Faster R-CNN**: High-accuracy region-based detection
- **EfficientDet**: Efficient and accurate
- Output: Bounding boxes, class labels, confidence scores

#### LIDAR-Based Detection
- **PointPillars**: Fast 3D object detection from point clouds
- **VoxelNet**: 3D convolutions on voxelized point clouds
- **PointNet/PointNet++**: Direct point cloud processing
- Output: 3D bounding boxes, object orientation

#### Tracking
- **SORT (Simple Online Realtime Tracking)**
- **DeepSORT**: SORT + appearance features
- **Multi-Object Tracking (MOT)**: Associate detections across frames

## 🔑 Key Concepts

- **Sensor Fusion**: Combining multiple sensors for robust perception
- **Kalman Filter**: Optimal estimation for tracking and state estimation
- **SLAM**: Building map while localizing simultaneously
- **HD Map**: High-definition map for precise localization
- **Object Detection**: Identifying and classifying objects (cars, pedestrians, etc.)

## 💡 Practical Example

```c
/* Simple Kalman Filter for vehicle position tracking */
typedef struct {
    float x;      // Position x
    float y;      // Position y
    float vx;     // Velocity x
    float vy;     // Velocity y
} VehicleState_t;

void KalmanFilter_Predict(VehicleState_t* state, float dt)
{
    // Predict next state (constant velocity model)
    state->x += state->vx * dt;
    state->y += state->vy * dt;
    
    // Update covariance (not shown for simplicity)
}

void KalmanFilter_Update(VehicleState_t* state, float meas_x, float meas_y)
{
    // Kalman gain calculation (simplified)
    float K = P / (P + R_measurement);
    
    // Update state with measurement
    state->x += K * (meas_x - state->x);
    state->y += K * (meas_y - state->y);
    
    // Update covariance
    P = (1 - K) * P;
}
```

## 📚 References

- Thrun, Sebastian. "Probabilistic Robotics"
- ISO 26262, ISO/PAS 21448 (SOTIF)
- YOLO: Redmon et al., PointPillars: Lang et al.
- ORB-SLAM, LOAM, Google Cartographer

## 🎯 Study Goals

- [ ] Implement Kalman filter for object tracking
- [ ] Understand SLAM loop closure
- [ ] Integrate HD map for localization
- [ ] Train/deploy object detection models (YOLO)
- [ ] Design multi-sensor fusion architecture
