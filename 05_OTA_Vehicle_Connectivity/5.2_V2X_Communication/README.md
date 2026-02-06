# 5.2 V2X Communication

Vehicle-to-Everything (V2X) communication enables vehicles to exchange information with each other and infrastructure for improved safety and efficiency.

## 📋 Contents

### 1. V2V, V2I, V2P

#### V2V (Vehicle-to-Vehicle)
- Direct communication between vehicles
- Share position, speed, heading, braking status
- Enable cooperative safety applications
- Range: 300-1000 meters

#### V2I (Vehicle-to-Infrastructure)
- Communication with roadside units (RSU)
- Traffic signals, road signs, toll booths
- Signal Phase and Timing (SPaT) messages
- Road condition warnings

#### V2P (Vehicle-to-Pedestrian)
- Communication with smartphones/wearables
- Pedestrian detection and collision warning
- Vulnerable road user (VRU) protection

#### V2N (Vehicle-to-Network)
- Communication via cellular networks
- Cloud services, traffic management centers
- Real-time traffic information
- Remote diagnostics

### 2. DSRC (802.11p) vs C-V2X (5G)

#### DSRC (Dedicated Short-Range Communications)
- Based on IEEE 802.11p (WiFi variant)
- 5.9 GHz frequency band
- Range: 300-1000 meters
- Latency: <50 ms
- Direct communication (no infrastructure needed)
- Mature technology (standardized)
- Status: Being phased out in some regions (e.g., US reallocated spectrum)

#### C-V2X (Cellular V2X)
- Based on 3GPP standards (4G LTE, 5G NR)
- Two modes:
  - **Direct (PC5)**: Vehicle-to-vehicle without cellular network
  - **Network (Uu)**: Via cellular base stations
- 5.9 GHz frequency band (same as DSRC)
- Range: 300-1000 meters (direct), unlimited (network)
- Latency: <20 ms (5G)
- Better non-line-of-sight (NLOS) performance
- Forward compatible with 5G
- Backed by automotive OEMs and telecom industry

#### Comparison

| Feature | DSRC (802.11p) | C-V2X (5G) |
|---------|----------------|------------|
| Technology | WiFi-based | Cellular-based |
| Maturity | Mature | Newer |
| Latency | <50 ms | <20 ms (5G) |
| Range (direct) | 300-1000m | 300-1000m |
| Range (network) | N/A | Unlimited |
| NLOS Performance | Moderate | Better |
| Infrastructure | Optional | Optional (direct), Required (network) |
| Future Evolution | Limited | 5G/6G evolution |

### 3. Basic Safety Messages (BSM)

**BSM** (Basic Safety Message) is the most fundamental V2X message.

#### BSM Part I (Broadcast every 100 ms)
- Vehicle position (latitude, longitude)
- Elevation
- Positional accuracy
- Speed
- Heading
- Steering wheel angle
- Acceleration (longitudinal, lateral, vertical)
- Brake status
- Vehicle size

#### BSM Part II (Event-triggered)
- Path history (recent positions)
- Path prediction (intended trajectory)
- Vehicle classification
- Lights status (headlights, brake lights, turn signals)

```c
/* BSM structure (simplified) */
typedef struct {
    uint32_t msg_count;        // Message sequence number
    uint8_t temp_id[4];        // Temporary vehicle ID (privacy)
    
    // Part I - Core data
    int32_t latitude;          // Degrees * 10^7
    int32_t longitude;         // Degrees * 10^7
    uint16_t elevation;        // Meters * 10
    uint16_t speed;            // m/s * 50
    uint16_t heading;          // Degrees * 80
    int16_t steering_angle;    // Degrees * 1.5
    int16_t accel_long;        // m/s² * 100
    int16_t accel_lat;         // m/s² * 100
    uint8_t brake_status;      // Bits: applied, ABS, traction control, etc.
    uint8_t vehicle_width;     // Meters * 10
    uint8_t vehicle_length;    // Meters * 10
    
    // Part II - Optional (event-triggered)
    PathHistory_t path_history;
    PathPrediction_t path_prediction;
    VehicleLights_t lights;
} BSM_t;

void TransmitBSM(void)
{
    BSM_t bsm;
    
    // Fill core data
    bsm.msg_count = GetMessageCount();
    bsm.latitude = GetLatitude() * 10000000;
    bsm.longitude = GetLongitude() * 10000000;
    bsm.elevation = GetElevation() * 10;
    bsm.speed = GetSpeed() * 50;
    bsm.heading = GetHeading() * 80;
    bsm.steering_angle = GetSteeringAngle() * 1.5;
    bsm.accel_long = GetLongitudinalAccel() * 100;
    bsm.accel_lat = GetLateralAccel() * 100;
    bsm.brake_status = GetBrakeStatus();
    
    // Broadcast BSM
    V2X_Transmit(&bsm, sizeof(BSM_t));
}
```

#### BSM Applications
- Forward Collision Warning (FCW)
- Emergency Electronic Brake Lights (EEBL)
- Intersection Movement Assist (IMA)
- Left Turn Assist (LTA)
- Blind Spot Warning (BSW)
- Do Not Pass Warning (DNPW)

### 4. V2X Applications

#### Safety Applications

**Forward Collision Warning (FCW)**
```c
void FCW_Application(void)
{
    BSM_t remote_vehicle;
    if (ReceiveBSM(&remote_vehicle))
    {
        // Calculate relative position and velocity
        float rel_x = remote_vehicle.latitude - ego_latitude;
        float rel_y = remote_vehicle.longitude - ego_longitude;
        float distance = sqrt(rel_x * rel_x + rel_y * rel_y);
        
        float rel_velocity = ego_speed - remote_vehicle.speed;
        
        // Calculate Time-to-Collision
        if (rel_velocity > 0)  // Approaching
        {
            float TTC = distance / rel_velocity;
            
            if (TTC < TTC_WARNING_THRESHOLD)
            {
                TriggerForwardCollisionWarning();
            }
        }
    }
}
```

**Intersection Collision Warning**
- Prevent collisions at intersections
- Use SPaT (Signal Phase and Timing) from traffic lights
- Warn driver if running red light or cross-traffic collision risk

**Emergency Vehicle Alert**
- Emergency vehicles broadcast special messages
- Other vehicles warned of approaching ambulance/fire truck
- Can prioritize traffic signals

#### Traffic Efficiency Applications

**Green Light Optimal Speed Advisory (GLOSA)**
- Receive SPaT from traffic signal
- Calculate optimal speed to arrive at green light
- Reduce stops, save fuel, lower emissions

**Cooperative Adaptive Cruise Control (CACC)**
- Enhanced ACC using V2V communication
- Shorter following distances (safer than sensor-only ACC)
- Platoon formation for highway efficiency

## 🔑 Key Concepts

- **V2X**: Vehicle-to-Everything communication
- **DSRC**: Dedicated Short-Range Communications (WiFi-based)
- **C-V2X**: Cellular V2X (LTE/5G-based)
- **BSM**: Basic Safety Message (core V2X message)
- **SPaT**: Signal Phase and Timing (traffic light info)

## 💡 Practical Example

```c
/* Simple V2X collision warning system */
void V2X_CollisionWarning(void)
{
    BSM_t remote_vehicles[MAX_VEHICLES];
    int count = ReceiveAllBSMs(remote_vehicles);
    
    for (int i = 0; i < count; i++)
    {
        // Calculate distance to remote vehicle
        float distance = CalculateDistance(ego_position, remote_vehicles[i].position);
        
        // Check if in potential collision path
        if (IsInCollisionPath(remote_vehicles[i]) && distance < COLLISION_WARNING_DISTANCE)
        {
            // Calculate time to collision
            float rel_speed = ego_speed - remote_vehicles[i].speed;
            float TTC = distance / rel_speed;
            
            if (TTC < 3.0)  // 3 seconds
            {
                DisplayWarning("Collision Risk Ahead");
                PlayAlertSound();
            }
        }
    }
}
```

## 📚 References

- SAE J2735 (DSRC Message Set Dictionary)
- SAE J2945 (V2V Applications)
- 3GPP TS 22.186 (V2X Services)
- ISO/TS 19091 (Intelligent Transport Systems - Cooperative ITS)
- ETSI EN 302 637 (V2X European Standards)

## 🎯 Study Goals

- [ ] Understand V2V, V2I, V2P communication types
- [ ] Compare DSRC and C-V2X technologies
- [ ] Implement BSM encoding/decoding
- [ ] Design V2X collision warning application
- [ ] Understand SPaT message format
- [ ] Explore CACC and platooning concepts
