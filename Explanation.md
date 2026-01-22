# Explanation

Explanation documentation provides **background knowledge** and **conceptual understanding**. These pages help you understand why things work the way they do.

## System Design

### [[Architecture Overview]]
High-level system architecture, component interactions, and design decisions.

### [[How Motion Detection Works]]
Deep dive into microwave Doppler radar and how the RCWL-0516 detects motion.

### [[Adaptive Filter Design]]
The algorithm behind false positive reduction and how it adapts to your environment.

### [[Security Model]]
Authentication, authorization, and security considerations for the sensor.

## Quick Concepts

### Why Microwave Radar?

Unlike PIR (passive infrared) sensors that detect heat signatures, microwave radar:
- Detects motion through walls, doors, and plastic
- Works regardless of ambient temperature
- Detects smaller movements
- Has fewer blind spots

### Why an Adaptive Filter?

Raw radar sensors are noisy. The adaptive filter:
- Learns the noise floor of your environment
- Distinguishes real motion from electrical interference
- Reduces false alarms without manual tuning
- Adjusts automatically over time

### Why MQTT for Home Assistant?

MQTT provides:
- Real-time updates (no polling required)
- Automatic device discovery
- Two-way communication (read status, change settings)
- Reliability through QoS and retained messages
- Low bandwidth and CPU usage
