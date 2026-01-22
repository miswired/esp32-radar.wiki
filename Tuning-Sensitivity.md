# Tuning Sensitivity

Optimize your motion sensor's detection sensitivity to reduce false alarms while reliably detecting actual motion.

## Understanding the Settings

Three main parameters control sensitivity:

| Parameter | Default | Range | Effect |
|-----------|---------|-------|--------|
| Trip Delay | 2 sec | 0-30 | Time motion must persist before alarm |
| Clear Timeout | 30 sec | 1-300 | Time without motion before alarm clears |
| Filter Threshold | 50% | 0-100 | Adaptive filter sensitivity |

## Filter Threshold Explained

The adaptive filter uses a moving average to distinguish real motion from noise:

- **Lower value (0-30%)**: More sensitive, catches small movements
- **Medium value (30-70%)**: Balanced detection
- **Higher value (70-100%)**: Less sensitive, ignores minor disturbances

```
Sensitivity:  HIGH ◄─────────────────────► LOW
Threshold:     0%         50%              100%
False alarms: MORE ◄─────────────────────► FEWER
```

## Quick Tuning Guide

### Too Many False Alarms

1. **Increase Filter Threshold** to 60-70%
2. **Increase Trip Delay** to 3-5 seconds
3. Check for interference sources (see below)

### Missing Real Motion

1. **Decrease Filter Threshold** to 30-40%
2. **Decrease Trip Delay** to 1-2 seconds
3. Verify sensor placement and orientation

### Alarm Stays Active Too Long

1. **Decrease Clear Timeout** to 15-20 seconds
2. This is cosmetic - doesn't affect detection

### Alarm Cycles On/Off Rapidly

1. **Increase Clear Timeout** to 45-60 seconds
2. **Increase Trip Delay** slightly

## Environment-Specific Tuning

### Living Room / Office
- Filter Threshold: 40-50%
- Trip Delay: 2-3 seconds
- Clear Timeout: 30 seconds

### Hallway / Entrance
- Filter Threshold: 30-40%
- Trip Delay: 1-2 seconds
- Clear Timeout: 20 seconds

### Garage / Workshop
- Filter Threshold: 60-70%
- Trip Delay: 3-5 seconds
- Clear Timeout: 60 seconds
- *Higher threshold due to electrical equipment*

### Outdoor / Covered Patio
- Filter Threshold: 70-80%
- Trip Delay: 5 seconds
- Clear Timeout: 30 seconds
- *Higher threshold due to environmental factors*

## Common Interference Sources

The RCWL-0516 microwave sensor can be triggered by:

| Source | Solution |
|--------|----------|
| Fluorescent lights | Move sensor away, increase filter |
| Motors/fans | Increase trip delay and filter |
| Moving curtains/blinds | Adjust sensor angle |
| Pets | Increase filter (may miss some human motion) |
| HVAC vents | Reposition sensor |
| WiFi routers | Increase physical distance |
| Microwave ovens | Keep sensor away from kitchen |

## Advanced: Monitoring Filter Level

The Diagnostics page shows the current filter level in real-time:

1. Go to `http://<sensor-ip>/diag`
2. Watch the **Filter Level** value
3. Normal idle: Should be low (0-20%)
4. During motion: Should rise significantly (60-100%)

If the idle level is consistently high, you have interference.

## Tuning Procedure

### Step 1: Establish Baseline

1. Set Filter Threshold to 50%
2. Set Trip Delay to 2 seconds
3. Set Clear Timeout to 30 seconds
4. Monitor for 24 hours
5. Note false alarm count and missed detections

### Step 2: Adjust for False Alarms

If false alarms occur:
1. Note when they happen (time of day, conditions)
2. Increase Filter Threshold by 10%
3. Monitor for another day
4. Repeat until false alarms are acceptable

### Step 3: Verify Detection

After reducing false alarms:
1. Walk through detection zone at normal pace
2. Verify alarm triggers reliably
3. If detection is poor, lower threshold slightly
4. Find the balance point

### Step 4: Fine-Tune Timing

Adjust trip delay and clear timeout for your use case:
- Security: Lower trip delay, longer clear timeout
- Automation: Higher trip delay, shorter clear timeout

## Remote Tuning via Home Assistant

If connected to Home Assistant, tune without visiting the sensor:

1. Find the Number entities in Home Assistant
2. Adjust **Filter Threshold**, **Trip Delay**, **Clear Timeout**
3. Changes apply immediately
4. Monitor the Motion binary sensor for results

## Diagnostic Data via API

Get current filter metrics:

```bash
curl http://<sensor-ip>/diagnostics | jq '.filterLevel'
```

This returns the current adaptive filter value (0.0 to 1.0).

## Reset to Defaults

If tuning goes wrong:

1. Go to **Settings** page
2. Click **Factory Reset** at the bottom
3. Reconfigure WiFi credentials
4. Start tuning from defaults

## Next Steps

- [[How Motion Detection Works]] - Understand the detection algorithm
- [[Adaptive Filter Design]] - Deep dive into the filter
- [[Hardware Reference]] - Sensor specifications
