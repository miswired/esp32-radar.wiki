# How Motion Detection Works

Understanding the physics and electronics behind motion detection helps you optimize placement and troubleshoot issues.

## Microwave Doppler Radar

The RCWL-0516 uses the Doppler effect to detect motion.

### The Doppler Effect

When a wave source and observer move relative to each other, the observed frequency changes:

```
Stationary object:      Reflected wave = Same frequency
        ─────────────────►
        ◄─────────────────

Moving toward sensor:   Reflected wave = Higher frequency
        ─────────────────►
        ◄═════════════════  (compressed)

Moving away from sensor: Reflected wave = Lower frequency
        ─────────────────►
        ◄─ ─ ─ ─ ─ ─ ─ ─   (stretched)
```

### RCWL-0516 Operation

1. **Transmit:** Continuously emits 3.18 GHz microwave signal
2. **Receive:** Antenna picks up reflected signals
3. **Mix:** Combines transmitted and received signals
4. **Detect:** Frequency difference indicates motion
5. **Output:** Digital HIGH when motion detected

```
┌──────────────────────────────────────────────────────┐
│                    RCWL-0516                          │
│                                                       │
│  ┌─────────┐     ┌─────────┐     ┌─────────────────┐│
│  │ 3.18GHz │────►│ Antenna │◄────│ Reflected       ││
│  │ Oscillator│    │  (TX/RX)│     │ Signal          ││
│  └────┬────┘     └────┬────┘     └─────────────────┘│
│       │               │                              │
│       ▼               ▼                              │
│  ┌─────────────────────────┐                        │
│  │        Mixer             │                        │
│  │  (Frequency Detection)   │                        │
│  └───────────┬─────────────┘                        │
│              │                                       │
│              ▼                                       │
│  ┌─────────────────────────┐     ┌────────────────┐│
│  │      Comparator          │────►│ Digital Output ││
│  │   (Threshold Detection)  │     │ (HIGH/LOW)     ││
│  └─────────────────────────┘     └────────────────┘│
│                                                       │
└──────────────────────────────────────────────────────┘
```

## Detection Characteristics

### What Causes Detection

| Movement | Detection | Notes |
|----------|-----------|-------|
| Walking person | Strong | Primary use case |
| Running | Very strong | Fast movement = larger frequency shift |
| Arm waving | Moderate | Depends on distance |
| Breathing | Weak/None | Too subtle for RCWL-0516 |
| Fans/motors | Variable | Depends on speed and distance |
| Vibration | Weak | May cause false triggers |

### Detection Range

The sensor's sensitivity varies with distance:

```
Detection Strength
       │
 100%  │▓▓▓▓▓▓▓▓
       │▓▓▓▓▓▓▓▓▓▓▓▓
  75%  │▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓
       │▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓
  50%  │▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓
       │▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓
  25%  │▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓
       │▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓
   0%  └────────────────────────────────────────
       0     1     2     3     4     5     6    7 meters
```

Typical detection: 5-7 meters, but highly dependent on:
- Object size and movement speed
- Obstacles between sensor and object
- Electrical interference
- Sensor orientation

### Detection Pattern

The antenna creates a roughly omnidirectional pattern:

```
         Top View                    Side View

         ╭───────╮                      │
       ╱           ╲                    │
      ╱             ╲                ╱──┴──╲
     │       ●       │              │   ●   │
      ╲             ╱                ╲─────╱
       ╲           ╱                    │
         ╰───────╯                      │

    ● = Sensor (strongest detection directly around sensor)
```

**Note:** Detection is slightly stronger in front of the antenna traces (check your module's orientation).

## Material Penetration

Microwaves at 3.18 GHz pass through some materials:

| Material | Penetration | Notes |
|----------|-------------|-------|
| Air | Full | No attenuation |
| Plastic | Full | Ideal for enclosures |
| Wood | Good | Some attenuation |
| Drywall | Good | Can detect through walls |
| Glass | Good | Standard windows |
| Brick | Partial | Significant attenuation |
| Concrete | Poor | Thick concrete blocks signal |
| Metal | None | Reflects/blocks completely |
| Water | Poor | High absorption |
| Human body | Partial | Reflects strongly from skin |

### Practical Implications

1. **Enclosures:** Use plastic, not metal
2. **Through walls:** Works for thin drywall, not masonry
3. **Mounting:** Keep sensor away from metal surfaces
4. **Behind furniture:** May detect through wooden furniture

## Comparison with PIR Sensors

| Feature | Microwave (RCWL-0516) | PIR |
|---------|----------------------|-----|
| Detection method | Radio waves | Infrared heat |
| Through walls | Yes | No |
| Works in dark | Yes | Yes |
| Affected by temperature | No | Yes |
| Pet immunity | No (detects all motion) | Some models |
| Power consumption | ~3 mA | ~0.1 mA |
| False triggers | More (RF interference) | Fewer |
| Detection angle | ~360° | ~110° typical |
| Range | 5-7m | 5-12m |

## Common Issues

### False Triggers

**Causes:**
- Fluorescent lights (switching ballast creates RF)
- Motors (brushed motors generate RF)
- HVAC airflow (moving reflective objects)
- WiFi routers (nearby 2.4 GHz interference)
- Vibration (sensor itself moving)

**Solutions:**
1. Increase filter threshold
2. Increase trip delay
3. Move sensor away from interference source
4. Add shielding (aluminum foil behind sensor)
5. Reorient sensor

### Missed Detections

**Causes:**
- Movement too slow
- Movement too far away
- Movement perpendicular to sensor (radial motion)
- Metal obstruction blocking signal

**Solutions:**
1. Decrease filter threshold
2. Reposition sensor closer
3. Angle sensor toward movement path
4. Remove metal obstructions

### Intermittent Detection

**Causes:**
- Edge of detection range
- Marginal signal strength
- Interference creating noise

**Solutions:**
1. Move sensor closer to detection area
2. Adjust filter settings
3. Check for new interference sources

## Optimizing Detection

### Placement Guidelines

1. **Height:** 1-2 meters works well
2. **Orientation:** Face the detection area
3. **Distance from walls:** 10+ cm from metal surfaces
4. **Avoid:** Direct proximity to WiFi routers, microwaves

### Angle Considerations

Movement directly toward/away from sensor produces the strongest Doppler shift. Movement perpendicular (across the sensor's "view") produces the weakest.

```
    Strong detection:           Weak detection:

         ●                           ●
         │                           │
         │                     ─────────────►
         ▼                    (moving across)
    (moving toward)
```

Position sensor so expected movement has a radial component.

## Next Steps

- [[Adaptive Filter Design]] - How the firmware filters noise
- [[Tuning Sensitivity]] - Optimize for your environment
- [[Hardware Reference]] - Sensor specifications
