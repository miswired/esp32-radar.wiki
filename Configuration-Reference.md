# Configuration Reference

Complete reference for all configuration options.

## Detection Settings

### Trip Delay

| Property | Value |
|----------|-------|
| Default | 2 |
| Range | 0-30 |
| Unit | seconds |
| NVS Key | `tripDelay` |

Time that motion must persist before triggering an alarm. Prevents brief, accidental triggers.

- **0**: Immediate alarm on any motion
- **1-5**: Good for most environments
- **5-30**: For high-interference areas

### Clear Timeout

| Property | Value |
|----------|-------|
| Default | 30 |
| Range | 1-300 |
| Unit | seconds |
| NVS Key | `clearTimeout` |

Time without motion before clearing the alarm and returning to idle.

- **10-20**: Quick response for automation
- **30-60**: Standard for most uses
- **60-300**: For areas with intermittent motion

### Filter Threshold

| Property | Value |
|----------|-------|
| Default | 50 |
| Range | 0-100 |
| Unit | percent |
| NVS Key | `filterThreshold` |

Adaptive filter sensitivity. Higher values require stronger/longer motion to trigger.

- **0-30**: High sensitivity
- **30-70**: Balanced
- **70-100**: Low sensitivity (fewer false alarms)

### Filter Window

| Property | Value |
|----------|-------|
| Default | 500 |
| Range | 100-5000 |
| Unit | milliseconds |
| NVS Key | `filterWindow` |

Time window for the moving average filter calculation. Longer windows smooth out noise better but add latency.

---

## HTTP Notification Settings

### Notification URL

| Property | Value |
|----------|-------|
| Default | (empty) |
| Max Length | 256 characters |
| NVS Key | `notifyUrl` |

URL to call when alarm triggers. Must include protocol (`http://` or `https://`).

### Use GET

| Property | Value |
|----------|-------|
| Default | false |
| NVS Key | `useGet` |

Send HTTP GET request on alarm.

### Use POST

| Property | Value |
|----------|-------|
| Default | false |
| NVS Key | `usePost` |

Send HTTP POST request on alarm.

---

## WLED Settings

### WLED Enabled

| Property | Value |
|----------|-------|
| Default | false |
| NVS Key | `wledEnabled` |

Enable WLED integration for visual alerts.

### WLED URL

| Property | Value |
|----------|-------|
| Default | (empty) |
| Max Length | 256 characters |
| NVS Key | `wledUrl` |

WLED JSON API endpoint. Format: `http://<ip>/json/state`

### WLED Payload

| Property | Value |
|----------|-------|
| Default | (empty) |
| Max Length | 512 characters |
| NVS Key | `wledPayload` |

JSON payload sent to WLED. Example: `{"on":true,"bri":255,"seg":[{"col":[[255,0,0]]}]}`

---

## MQTT Settings

### MQTT Enabled

| Property | Value |
|----------|-------|
| Default | false |
| NVS Key | `mqttEnabled` |

Enable MQTT client and Home Assistant Discovery.

### MQTT Host

| Property | Value |
|----------|-------|
| Default | (empty) |
| Max Length | 64 characters |
| NVS Key | `mqttHost` |

MQTT broker hostname or IP address.

### MQTT Port

| Property | Value |
|----------|-------|
| Default | 1883 |
| Range | 1-65535 |
| NVS Key | `mqttPort` |

MQTT broker port. Standard: 1883, TLS: 8883.

### MQTT Username

| Property | Value |
|----------|-------|
| Default | (empty) |
| Max Length | 32 characters |
| NVS Key | `mqttUser` |

MQTT authentication username.

### MQTT Password

| Property | Value |
|----------|-------|
| Default | (empty) |
| Max Length | 64 characters |
| NVS Key | `mqttPass` |

MQTT authentication password. Stored encrypted.

### MQTT Use TLS

| Property | Value |
|----------|-------|
| Default | false |
| NVS Key | `mqttUseTls` |

Enable TLS encryption for MQTT connection.

### MQTT Device Name

| Property | Value |
|----------|-------|
| Default | "Microwave Motion Sensor" |
| Max Length | 32 characters |
| NVS Key | `mqttDeviceName` |

Device name displayed in Home Assistant.

---

## Security Settings

### Web Password

| Property | Value |
|----------|-------|
| Default | (none) |
| Max Length | 64 characters |
| NVS Key | `webPassHash` |

Password for web interface login. Stored as SHA-256 hash.

### API Key

| Property | Value |
|----------|-------|
| Default | (none) |
| Length | 32 characters |
| NVS Key | `apiKey` |

API key for REST API authentication. Generated via web interface.

---

## WiFi Settings

### SSID

| Property | Value |
|----------|-------|
| Source | credentials.h |
| Compile-time | Yes |

WiFi network name. Set in `credentials.h` before compiling.

### Password

| Property | Value |
|----------|-------|
| Source | credentials.h |
| Compile-time | Yes |

WiFi password. Set in `credentials.h` before compiling.

---

## System Settings

These are fixed at compile time:

| Setting | Value | Location |
|---------|-------|----------|
| Sensor Pin | GPIO 13 | `SENSOR_PIN` |
| LED Pin | GPIO 2 | `LED_PIN` |
| Web Server Port | 80 | Fixed |
| MQTT Keep-alive | 60 seconds | Fixed |
| Diagnostics Interval | 60 seconds | Fixed |

---

## NVS Storage

Configuration is stored in ESP32's Non-Volatile Storage (NVS):

- **Namespace:** `motion_sensor`
- **Survives:** Power cycles, firmware updates (usually)
- **Cleared by:** Factory reset, NVS erase

### Factory Reset

Clears all NVS settings:
1. Web interface: Settings → Factory Reset
2. API: `POST /factory-reset`
3. Manual: `esptool.py erase_flash`

---

## Configuration via API

### Read Configuration

```bash
curl -H "X-API-Key: your-key" http://<ip>/config
```

### Update Configuration

```bash
curl -X POST -H "X-API-Key: your-key" \
  -H "Content-Type: application/json" \
  -d '{"tripDelay": 5, "filterThreshold": 60}' \
  http://<ip>/config
```

### Update via MQTT

```bash
mosquitto_pub -h broker -t "mw_motion_<id>/trip_delay/set" -m "5"
```
