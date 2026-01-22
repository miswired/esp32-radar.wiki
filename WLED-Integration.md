# WLED Integration

Set up visual alerts using WLED-powered LED strips that flash or change color when motion is detected.

## What is WLED?

[WLED](https://kno.wled.ge/) is firmware for ESP8266/ESP32 that controls addressable LED strips. It provides a JSON API that this motion sensor can trigger.

## Prerequisites

- WLED device set up and running on your network
- ESP32 motion sensor configured and working
- Both devices on the same network

## Part 1: Find Your WLED Device

1. Open your WLED device's web interface
2. Note the IP address (e.g., `192.168.1.50`)
3. Go to **Config** → **Security & Updates**
4. Note if you have a password set (OTA Password)

## Part 2: Create a WLED Preset (Optional)

For complex effects, create a preset in WLED:

1. In WLED, configure the effect you want for alerts (e.g., red flash)
2. Click the **Save** icon
3. Save as a preset (e.g., Preset 1)
4. Note the preset number

## Part 3: Configure the Motion Sensor

1. Open the sensor's web interface: `http://<sensor-ip>/`
2. Go to **Settings**
3. Find the **WLED Integration** section

### Basic Configuration

| Field | Value |
|-------|-------|
| Enable WLED | ✓ Check |
| WLED URL | `http://192.168.1.50/json/state` |

### WLED Payload

The payload is JSON sent to WLED when motion triggers. Examples:

**Simple: Turn on red at full brightness**
```json
{"on":true,"bri":255,"seg":[{"col":[[255,0,0]]}]}
```

**Use a preset**
```json
{"on":true,"ps":1}
```

**Flash effect in red**
```json
{"on":true,"bri":255,"seg":[{"fx":9,"col":[[255,0,0]]}]}
```

**Police lights effect**
```json
{"on":true,"bri":255,"seg":[{"fx":49,"sx":128}]}
```

### Common WLED Payload Options

| Key | Description | Example |
|-----|-------------|---------|
| `on` | Turn on/off | `true` or `false` |
| `bri` | Brightness (0-255) | `255` |
| `ps` | Load preset number | `1` |
| `seg` | Segment settings | See below |
| `fx` | Effect ID | `9` (strobe) |
| `sx` | Effect speed | `128` |
| `col` | Colors array | `[[255,0,0]]` (red) |

### Segment Color Examples

| Color | RGB Value |
|-------|-----------|
| Red | `[[255,0,0]]` |
| Green | `[[0,255,0]]` |
| Blue | `[[0,0,255]]` |
| White | `[[255,255,255]]` |
| Orange | `[[255,165,0]]` |
| Purple | `[[128,0,128]]` |

## Part 4: Test the Integration

1. Click the **Test WLED** button in Settings
2. Your WLED device should respond with the configured effect
3. If it works, click **Save**

## Part 5: Automatic Behavior

Once configured:
- When **alarm activates** → WLED receives your payload
- The alarm state continues until motion stops + clear timeout
- WLED stays in the triggered state (you may want to add a timeout in WLED)

### Resetting WLED After Alert

WLED doesn't automatically reset after the motion clears. Options:

**Option 1: Use Home Assistant automation**
```yaml
automation:
  - alias: "Reset WLED after motion"
    trigger:
      - platform: state
        entity_id: binary_sensor.microwave_motion_sensor_motion
        to: "off"
    action:
      - service: rest_command.wled_reset
# Define rest_command in configuration.yaml:
# rest_command:
#   wled_reset:
#     url: "http://192.168.1.50/json/state"
#     method: POST
#     payload: '{"on":true,"bri":50,"seg":[{"fx":0,"col":[[255,255,255]]}]}'
```

**Option 2: Set WLED timeout**
In WLED: Config → Time & Macros → set a timeout to return to default state

**Option 3: Use webhook with off payload**
Configure a second webhook notification for the clear event (advanced)

## Example Configurations

### Alert: Red strobe flash
```json
{"on":true,"bri":255,"seg":[{"fx":9,"col":[[255,0,0]],"sx":200}]}
```

### Alert: Blue pulse
```json
{"on":true,"bri":200,"seg":[{"fx":2,"col":[[0,0,255]],"sx":100}]}
```

### Alert: Load Preset 1
```json
{"on":true,"ps":1}
```

### Subtle: Dim orange glow
```json
{"on":true,"bri":50,"seg":[{"col":[[255,100,0]]}]}
```

## Troubleshooting

### WLED not responding

1. **Check URL format**: Must be `http://<ip>/json/state`
2. **Test in browser**: Navigate to `http://<wled-ip>/json/state` to verify WLED is accessible
3. **Check network**: Both devices must be on same network/VLAN
4. **CORS issues**: WLED should accept requests from any origin by default

### Invalid payload error

1. Validate your JSON at [jsonlint.com](https://jsonlint.com)
2. Ensure proper quoting (use double quotes for JSON keys)
3. Check WLED API documentation for valid keys

### Effect not working

1. Verify the effect ID exists in your WLED version
2. Check that segment 0 exists and has LEDs assigned
3. Try a simpler payload first (just `{"on":true}`)

## WLED Effect IDs Reference

Common effects (IDs may vary by WLED version):

| ID | Effect |
|----|--------|
| 0 | Solid |
| 1 | Blink |
| 2 | Breathe |
| 9 | Strobe |
| 10 | Strobe Rainbow |
| 25 | Chase |
| 49 | Police |
| 57 | Fire |

Full list: In WLED, go to `/json/effects` or check the [WLED documentation](https://kno.wled.ge/features/effects/).

## Next Steps

- [[Home Assistant Setup]] - Combine with Home Assistant for more control
- [[Webhook Notifications]] - Add phone notifications
- [[Tuning Sensitivity]] - Reduce false triggers
