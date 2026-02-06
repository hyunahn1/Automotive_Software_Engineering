# 4.1 Sensor Technologies

Modern autonomous vehicles rely on multiple sensor modalities to perceive their environment. This section covers the primary sensors used in ADAS and autonomous driving systems.

## 📋 Contents

### 1. LIDAR (Point Cloud)

**LIDAR** (Light Detection and Ranging) uses laser pulses to measure distances and create 3D point clouds.

#### Working Principle
- Emit laser pulses (typically 905nm or 1550nm wavelength)
- Measure time-of-flight (ToF) for reflected light
- Distance = (Speed of Light × Time) / 2
- Rotate/scan to build 3D point cloud

#### LIDAR Types
- **Mechanical Rotating**: 360° field of view (e.g., Velodyne)
- **Solid-State**: No moving parts, limited FoV
- **MEMS-based**: Micro-mirrors for scanning
- **Flash LIDAR**: Illuminate entire scene at once

#### Specifications
- **Range**: 50-300m (depending on model)
- **Accuracy**: ±2-5 cm
- **Resolution**: 0.1-0.4° angular resolution
- **Points per second**: 300K-2.2M
- **Field of View**: 360° (rotating) or 120° (solid-state)

#### Advantages
- High accuracy 3D measurements
- Works in darkness
- Direct depth measurement
- Robustness to lighting conditions

#### Disadvantages
- Expensive (though costs decreasing)
- Affected by weather (rain, fog, snow)
- Limited range in adverse conditions
- Large data bandwidth

#### Applications
- 3D mapping and localization
- Object detection and tracking
- Free space detection
- High-definition maps creation

### 2. RADAR (4D, Doppler)

**RADAR** (Radio Detection and Ranging) uses radio waves to detect objects and measure their velocity.

#### Working Principle
- Transmit radio waves (typically 77 GHz or 24 GHz)
- Measure reflected signals
- **Doppler effect**: Measure velocity from frequency shift
- **FMCW** (Frequency Modulated Continuous Wave): Measure range and velocity

#### RADAR Types
- **Long-Range RADAR (LRR)**: 77 GHz, up to 250m
- **Mid-Range RADAR (MRR)**: 77 GHz, up to 100m
- **Short-Range RADAR (SRR)**: 24 GHz, up to 30m
- **4D Imaging RADAR**: Adds elevation angle (4th dimension)

#### Specifications
- **Range**: 1-300m (depending on type)
- **Accuracy**: ±0.1-0.5 m (range), ±0.1-0.5 m/s (velocity)
- **Field of View**: ±60° (LRR) to ±150° (SRR)
- **Update rate**: 50-100 Hz

#### Advantages
- Works in all weather conditions (rain, fog, snow)
- Direct velocity measurement (Doppler)
- Long range
- Relatively inexpensive
- Penetrates through obstacles (e.g., bumpers)

#### Disadvantages
- Lower resolution than LIDAR/camera
- Limited ability to classify objects
- Reflections from metal objects (clutter)
- Difficulty with stationary objects (for some RADAR types)

#### Applications
- Adaptive Cruise Control (ACC)
- Automatic Emergency Braking (AEB)
- Blind Spot Detection (BSD)
- Cross Traffic Alert (CTA)

### 3. Camera (Monocular, Stereo)

**Cameras** provide rich visual information for object detection, classification, and lane detection.

#### Camera Types

**Monocular Camera**
- Single camera
- 2D image, no direct depth
- Depth estimation via monoDepth networks (AI) or motion
- Low cost, widely used

**Stereo Camera**
- Two cameras (baseline separation 10-30 cm)
- Depth via disparity calculation
- Similar to human binocular vision
- More accurate depth than monocular

**Surround View (Multi-Camera)**
- 4-6 cameras around vehicle
- 360° view for parking assistance
- Bird's-eye view generation via stitching

**Thermal Camera (IR)**
- Detects heat signatures
- Works in darkness
- Pedestrian detection at night

#### Specifications
- **Resolution**: 1-8 MP (1280x960 to 4K)
- **Frame rate**: 30-60 FPS
- **Field of View**: 50-120° (depending on lens)
- **Dynamic range**: HDR cameras for varying lighting
- **Processing**: ISP (Image Signal Processor) + AI accelerator

#### Advantages
- Rich visual information (color, texture, text)
- Object classification (cars, pedestrians, signs, etc.)
- Lane marking detection
- Traffic sign recognition
- Relatively inexpensive

#### Disadvantages
- Sensitive to lighting (glare, shadows, darkness)
- Affected by weather (rain on lens, fog)
- Requires significant processing (AI inference)
- No direct depth (for monocular)

#### Applications
- Lane Keep Assist (LKA)
- Traffic Sign Recognition (TSR)
- Pedestrian detection
- Object detection and classification
- Parking assistance

### 4. Ultrasonic Sensors

**Ultrasonic sensors** emit sound waves (40-50 kHz) and measure time-of-flight for short-range detection.

#### Working Principle
- Emit ultrasonic pulse
- Measure echo return time
- Distance = (Speed of Sound × Time) / 2
- Speed of sound ≈ 343 m/s

#### Specifications
- **Range**: 0.15-5 meters
- **Accuracy**: ±1-3 cm
- **Field of View**: ±50-60° cone
- **Update rate**: 10-20 Hz

#### Advantages
- Very low cost
- Reliable for short distances
- Works in darkness
- Simple to integrate

#### Disadvantages
- Very limited range
- Low resolution
- Affected by temperature (speed of sound varies)
- Difficulty with soft/angled surfaces
- Slow update rate

#### Applications
- Parking assistance (front/rear sensors)
- Blind spot monitoring (low-speed)
- Cross traffic alert (parking)
- Automatic parking

## 🔑 Key Concepts

- **LIDAR**: High-accuracy 3D point cloud, expensive, weather-sensitive
- **RADAR**: All-weather, direct velocity, lower resolution
- **Camera**: Rich visual info, classification, lighting-sensitive
- **Ultrasonic**: Short-range, low-cost, parking assistance
- **Sensor Fusion**: Combining multiple sensors for robustness

## 💡 Practical Examples

### Example 1: Sensor Comparison Table

| Feature | LIDAR | RADAR | Camera | Ultrasonic |
|---------|-------|-------|--------|------------|
| Range | 50-300m | 1-300m | 50-150m | 0.15-5m |
| Accuracy | ±2-5cm | ±10-50cm | N/A (2D) | ±1-3cm |
| Weather Resistance | Moderate | Excellent | Poor | Good |
| Object Classification | Limited | Poor | Excellent | None |
| Velocity Measurement | Indirect | Direct (Doppler) | Indirect | Indirect |
| Cost | High | Medium | Low | Very Low |
| Processing | Moderate | Low | High (AI) | Low |

### Example 2: Sensor Placement in Vehicle

```
        [Front Camera]
    [LIDAR on roof - optional]
             |
   [LRR] ────●──── [LRR]     (Long Range RADAR)
         Front View
             
[MRR]─────────────────[MRR]  (Mid Range RADAR - sides)
             
  [SRR] [SRR]   [SRR] [SRR]  (Short Range RADAR - corners)
  Front           Rear
  
  [USS] [USS] [USS] [USS]    (Ultrasonic Sensors)
  
  [Rear Camera] [Side Cameras]
```

### Example 3: Sensor Data Processing Pipeline
```c
/* Autonomous driving perception pipeline */

void PerceptionPipeline(void)
{
    /* 1. Acquire sensor data */
    PointCloud lidar_data = GetLIDARData();
    RadarTargets radar_data = GetRADARData();
    Image camera_image = GetCameraImage();
    
    /* 2. Process individual sensors */
    LIDARObjects lidar_objects = ProcessLIDAR(lidar_data);  // Clustering
    RADARObjects radar_objects = ProcessRADAR(radar_data);  // Tracking
    CameraObjects camera_objects = ProcessCamera(camera_image);  // CNN detection
    
    /* 3. Sensor fusion */
    FusedObjects all_objects = SensorFusion(lidar_objects, 
                                             radar_objects, 
                                             camera_objects);
    
    /* 4. Tracking and prediction */
    TrackedObjects tracked = ObjectTracking(all_objects);
    PredictedTrajectories predictions = PredictMotion(tracked);
    
    /* 5. Send to planning module */
    SendToPlanner(predictions);
}
```

## 📚 References

- SAE J3016 (Levels of Driving Automation)
- ISO 26262 (Functional Safety for ADAS)
- ISO/PAS 21448 (SOTIF - Safety of the Intended Functionality)
- LIDAR manufacturers: Velodyne, Luminar, Innoviz, Ouster
- RADAR manufacturers: Bosch, Continental, Aptiv
- Camera manufacturers: Mobileye, Bosch, Continental

## 🎯 Study Goals

- [ ] Understand working principles of each sensor type
- [ ] Compare sensor characteristics (range, accuracy, weather resistance)
- [ ] Design optimal sensor placement for vehicle
- [ ] Understand sensor limitations and failure modes
- [ ] Learn sensor calibration techniques
- [ ] Explore sensor fusion strategies
