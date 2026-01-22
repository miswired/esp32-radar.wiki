# Adaptive Filter Design

The adaptive filter is key to reliable motion detection. It distinguishes real motion from noise without requiring manual calibration.

## The Problem

Raw sensor output is noisy:

```
Real motion events:        ████         ████████

Noise (interference):      █ █  ██ █  █  █  ██ █ █  ██  █

Combined raw signal:       ███████████████████████████████

                          (Hard to tell what's real motion!)
```

Simply triggering on HIGH would cause constant false alarms.

## The Solution: Moving Average Filter

Instead of reacting to instantaneous readings, we track the **average** sensor state over time.

### Algorithm

```
Every sample (every ~10ms):
    1. Read sensor (0 or 1)
    2. Add to circular buffer
    3. Calculate average of buffer
    4. If average > threshold: motion detected
```

### Visual Explanation

```
Raw sensor:     0 0 1 0 1 1 1 1 1 1 1 0 1 0 0 0 0 0 1 0 0 0 0 0
                └─────────────────────────────────────────────┘
                                 Time →

Buffer (last 50 samples):
                [0,0,1,0,1,1,1,1,1,1,1,0,1,0,0,0,0,0,1,0,0,0,0,0...]

Average:        0.1 → 0.2 → 0.4 → 0.6 → 0.8 → 0.7 → 0.5 → 0.3 → 0.1
                  │           │           │
                  │     ┌─────┴─────┐     │
Threshold (0.5): ─┼─────│───────────│─────┼─────────────────────
                  │     │  MOTION   │     │
                  │     │  DETECTED │     │
                  │     └───────────┘     │
```

## Implementation Details

### Buffer Size

The filter window (default: 500ms) determines buffer size:

```
Buffer size = Filter window / Sample interval
            = 500ms / 10ms
            = 50 samples
```

**Trade-offs:**
- Longer window → Better noise rejection → Slower response
- Shorter window → Faster response → More false triggers

### Threshold

The filter threshold (default: 50%) sets detection sensitivity:

```
Motion detected when: average > (threshold / 100)
                     average > 0.50

Example:
  Raw readings: 1,1,0,1,1,1,0,1,1,1  (8 of 10 = 0.80)
  Threshold: 50% (0.50)
  Result: 0.80 > 0.50 → MOTION DETECTED
```

**Trade-offs:**
- Lower threshold → More sensitive → More false alarms
- Higher threshold → Less sensitive → May miss quick motion

### Code Concept

```cpp
// Simplified filter logic
class AdaptiveFilter {
    CircularBuffer<bool, 50> buffer;
    float threshold = 0.50;

    bool update(bool sensorReading) {
        buffer.push(sensorReading);

        // Calculate average
        int sum = 0;
        for (int i = 0; i < buffer.size(); i++) {
            sum += buffer[i] ? 1 : 0;
        }
        float average = (float)sum / buffer.size();

        return average > threshold;
    }
};
```

## Adaptive Behavior

The filter "adapts" by virtue of the moving average:

### Adapting to Noise

If there's constant low-level noise:
```
Noisy signal:   1 0 0 1 0 0 1 0 0 1 0 0  (average: ~0.25)
Threshold:      0.50
Result:         No false alarm (0.25 < 0.50)
```

The noise is "averaged out" below the threshold.

### Adapting to Real Motion

When actual motion occurs:
```
Before motion:  0 0 0 0 0 0 0 0 0 0 0 0  (average: 0.0)
During motion:  1 1 1 1 1 1 1 1 1 1 1 1  (average: 1.0)
After motion:   0 0 0 0 0 0 0 0 0 0 0 0  (average: 0.0)

The average rises quickly with sustained motion.
```

### Adapting to Brief Glitches

Brief interference spikes are filtered:
```
Signal:         0 0 0 0 1 1 0 0 0 0 0 0  (average: ~0.17)
                        ↑ ↑
                     Glitch
Result:         No false alarm (0.17 < 0.50)
```

## Filter Level Monitoring

The current filter level is exposed in diagnostics:

**API:** `GET /diagnostics` → `filterLevel` (0-100%)

**MQTT:** `mw_motion_<id>/diagnostics` → `filterLevel`

**Interpretation:**
- 0-20%: Quiet, no motion
- 20-50%: Some activity or noise
- 50%+: Motion likely (above default threshold)

## Tuning Guidelines

### For High-Interference Environments

```
Problem: Fluorescent lights, motors causing false triggers
Solution:
  - Increase threshold to 60-70%
  - Increase filter window to 750-1000ms
  - Increase trip delay to 3-5 seconds
```

### For Quick-Response Applications

```
Problem: Need faster detection, low interference
Solution:
  - Decrease threshold to 30-40%
  - Decrease filter window to 250-300ms
  - Decrease trip delay to 1 second
```

### For Outdoor/Variable Environments

```
Problem: Wind, animals, varying conditions
Solution:
  - Increase threshold to 70-80%
  - Keep filter window at 500ms
  - Increase trip delay to 5 seconds
```

## Why Not More Sophisticated Algorithms?

We considered but rejected:
- **Machine learning:** Too complex for ESP32, needs training data
- **FFT analysis:** High CPU/memory usage
- **Kalman filter:** Overkill for binary input
- **Hysteresis:** Already implemented via trip delay

The moving average provides:
- Predictable behavior
- Low computational overhead
- Easy to understand and tune
- Good enough for most use cases

## Debugging the Filter

### Symptom: Too Many False Alarms

1. Check filter level in diagnostics when idle
   - If consistently > 20%: environmental noise
   - Solution: Increase threshold, find interference source

2. Check if alarms cluster at certain times
   - Fluorescent lights turning on?
   - HVAC cycles?

### Symptom: Missed Detections

1. Check filter level during known motion
   - If it rises but stays below threshold: threshold too high
   - Solution: Decrease threshold

2. Check if detection is position-dependent
   - Motion perpendicular to sensor?
   - Solution: Reposition sensor

### Symptom: Delayed Detection

1. Filter window too long
   - Solution: Decrease filter window

2. Trip delay too long
   - Solution: Decrease trip delay

## Next Steps

- [[Tuning Sensitivity]] - Practical tuning guide
- [[How Motion Detection Works]] - Sensor physics
- [[Configuration Reference]] - All filter parameters
