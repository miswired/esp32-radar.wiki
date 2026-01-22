# Your First Detection

Now that your sensor is running, let's understand how it detects motion and how to interpret its feedback.

## Understanding the LED Indicator

The ESP32's built-in LED (GPIO 2) shows the current state:

| LED State | Meaning |
|-----------|---------|
| OFF | Idle - No motion detected |
| ON | Active - Motion detected, alarm triggered |

## The Motion Detection States

The sensor uses a state machine with four states:

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│   ┌──────┐    motion    ┌──────────────────┐               │
│   │ IDLE │─────────────►│ MOTION_DETECTED  │               │
│   └──────┘              └────────┬─────────┘               │
│       ▲                          │                          │
│       │                    trip delay                       │
│       │                    expires                          │
│       │                          ▼                          │
│       │                 ┌──────────────────┐               │
│       │                 │  ALARM_ACTIVE    │◄──┐           │
│       │                 └────────┬─────────┘   │           │
│       │                          │             │ more      │
│       │                    no motion           │ motion    │
│       │                          ▼             │           │
│       │                 ┌──────────────────┐   │           │
│       └─────────────────│ ALARM_CLEARING   │───┘           │
│          clear timeout  └──────────────────┘               │
│          expires                                            │
└─────────────────────────────────────────────────────────────┘
```

### State Descriptions

1. **IDLE** - No motion, sensor is watching
2. **MOTION_DETECTED** - Motion seen, waiting for trip delay
3. **ALARM_ACTIVE** - Alarm triggered, LED on, notifications sent
4. **ALARM_CLEARING** - No motion, waiting before returning to idle

## Using the Web Dashboard

Open your browser to `http://<device-ip>/` to see the dashboard.

### Status Card

The main status shows:
- **Current State** - Which state the sensor is in
- **Motion** - Whether motion is currently being detected
- **Last Alarm** - When the last alarm was triggered

### Statistics

- **Alarm Count** - Total number of alarm events since boot
- **Motion Events** - Total motion detections (raw sensor triggers)
- **Uptime** - How long the device has been running
- **WiFi Signal** - Connection strength in dBm

## Testing Motion Detection

1. **Stand still** - The dashboard should show "IDLE" state
2. **Wave your hand** near the sensor - You should see:
   - State changes to "MOTION_DETECTED"
   - After the trip delay, state changes to "ALARM_ACTIVE"
   - The LED turns ON
3. **Stop moving** - After the clear timeout:
   - State changes to "ALARM_CLEARING"
   - Then back to "IDLE"
   - LED turns OFF

## Understanding the Timing

Two key settings control the timing:

### Trip Delay (default: 2 seconds)
How long motion must persist before triggering an alarm. This prevents brief, accidental triggers.

### Clear Timeout (default: 30 seconds)
How long to wait with no motion before clearing the alarm. This prevents the alarm from rapidly toggling on/off.

## Adjusting Sensitivity

If the sensor is too sensitive (false alarms) or not sensitive enough:

1. Go to **Settings** in the web interface
2. Find **Filter Threshold** (default: 50%)
   - **Higher value** = Less sensitive (fewer false alarms)
   - **Lower value** = More sensitive (detects smaller movements)
3. Click **Save**

See [[Tuning Sensitivity]] for detailed guidance.

## What the Sensor Can Detect

The RCWL-0516 uses microwave Doppler radar at 3.18 GHz:

**Can detect:**
- Human movement (walking, arm waving)
- Large pets (dogs, cats moving quickly)
- Movement through thin walls, doors, plastic

**Cannot detect:**
- Stationary objects or people
- Very slow movement
- Movement behind thick metal or concrete

**Detection range:** Approximately 5-7 meters

## Next Steps

Now that you understand basic operation:

- [[Home Assistant Setup]] - Integrate with your smart home
- [[Tuning Sensitivity]] - Optimize for your environment
- [[Webhook Notifications]] - Get alerts on your phone

## Common Questions

### Why does the alarm stay active even when I stop moving?
The clear timeout (default 30 seconds) keeps the alarm active briefly. This is intentional to prevent rapid on/off cycling.

### The sensor seems to trigger randomly
This could be interference from fluorescent lights, motors, or other electronics. See [[Tuning Sensitivity]] for solutions.

### Can I change the GPIO pin?
Yes, modify `SENSOR_PIN` in the firmware. See [[Hardware Reference]] for recommended pins.
