# MQTT Reference

Complete MQTT topic and payload documentation for Home Assistant integration.

## Topic Structure

All topics use the device's unique chip ID:

```
mw_motion_<chip_id>/<entity>/<function>
```

Example for device with chip ID `abc123`:
```
mw_motion_abc123/motion/state
```

## Finding Your Chip ID

1. **Serial Monitor:** Look for `[MQTT] Device ID: mw_motion_abc123`
2. **About Page:** Shows the device ID
3. **MQTT Explorer:** Browse topics under `homeassistant/` or `mw_motion_`

---

## Published Topics (Sensor → Broker)

### Motion State

**Topic:** `mw_motion_<id>/motion/state`

**Payload:** `ON` or `OFF`

**Frequency:** On state change

```
ON  = Alarm active (motion detected and confirmed)
OFF = Idle (no motion)
```

---

### Diagnostics

**Topic:** `mw_motion_<id>/diagnostics`

**Payload:** JSON

**Frequency:** Every 60 seconds

```json
{
  "rssi": -45,
  "uptime": 3600,
  "freeHeap": 245760,
  "alarmCount": 42,
  "motionCount": 156,
  "filterLevel": 15,
  "ipAddress": "192.168.1.100"
}
```

| Field | Type | Unit | Description |
|-------|------|------|-------------|
| rssi | integer | dBm | WiFi signal strength |
| uptime | integer | seconds | Time since boot |
| freeHeap | integer | bytes | Available memory |
| alarmCount | integer | count | Total alarm events |
| motionCount | integer | count | Total motion events |
| filterLevel | integer | % | Current filter value (0-100) |
| ipAddress | string | - | Device IP address |

---

### Number Entity States

**Topics:**
- `mw_motion_<id>/trip_delay/state`
- `mw_motion_<id>/clear_timeout/state`
- `mw_motion_<id>/filter_threshold/state`

**Payload:** Integer value

**Frequency:** On change and every 60 seconds

---

### Availability

**Topic:** `mw_motion_<id>/availability`

**Payload:** `online` or `offline`

**Frequency:** On connect; `offline` sent by broker via LWT on disconnect

---

## Subscribed Topics (Broker → Sensor)

### Number Entity Commands

The sensor subscribes to command topics for remote control:

**Topics:**
- `mw_motion_<id>/trip_delay/set`
- `mw_motion_<id>/clear_timeout/set`
- `mw_motion_<id>/filter_threshold/set`

**Payload:** Integer value

**Example:** Set trip delay to 5 seconds:
```
Topic: mw_motion_abc123/trip_delay/set
Payload: 5
```

---

## Home Assistant Discovery

The sensor publishes discovery messages to automatically configure entities in Home Assistant.

### Discovery Topic Format

```
homeassistant/<component>/mw_motion_<id>/<entity>/config
```

### Binary Sensor (Motion)

**Topic:** `homeassistant/binary_sensor/mw_motion_<id>/motion/config`

**Payload:**

```json
{
  "name": "Motion",
  "unique_id": "mw_motion_abc123_motion",
  "device_class": "motion",
  "state_topic": "mw_motion_abc123/motion/state",
  "availability_topic": "mw_motion_abc123/availability",
  "payload_on": "ON",
  "payload_off": "OFF",
  "device": {
    "identifiers": ["mw_motion_abc123"],
    "name": "Microwave Motion Sensor",
    "model": "ESP32 + RCWL-0516",
    "manufacturer": "DIY"
  }
}
```

### Diagnostic Sensors

**Topics:**
- `homeassistant/sensor/mw_motion_<id>/rssi/config`
- `homeassistant/sensor/mw_motion_<id>/uptime/config`
- `homeassistant/sensor/mw_motion_<id>/free_heap/config`
- `homeassistant/sensor/mw_motion_<id>/alarm_count/config`
- `homeassistant/sensor/mw_motion_<id>/motion_count/config`
- `homeassistant/sensor/mw_motion_<id>/filter_level/config`
- `homeassistant/sensor/mw_motion_<id>/ip_address/config`

**Example (WiFi Signal):**

```json
{
  "name": "WiFi Signal",
  "unique_id": "mw_motion_abc123_rssi",
  "device_class": "signal_strength",
  "unit_of_measurement": "dBm",
  "state_topic": "mw_motion_abc123/diagnostics",
  "value_template": "{{ value_json.rssi }}",
  "entity_category": "diagnostic",
  "device": { ... }
}
```

### Number Controls

**Topics:**
- `homeassistant/number/mw_motion_<id>/trip_delay/config`
- `homeassistant/number/mw_motion_<id>/clear_timeout/config`
- `homeassistant/number/mw_motion_<id>/filter_threshold/config`

**Example (Trip Delay):**

```json
{
  "name": "Trip Delay",
  "unique_id": "mw_motion_abc123_trip_delay",
  "command_topic": "mw_motion_abc123/trip_delay/set",
  "state_topic": "mw_motion_abc123/trip_delay/state",
  "min": 0,
  "max": 30,
  "step": 1,
  "unit_of_measurement": "s",
  "device": { ... }
}
```

---

## Connection Parameters

| Parameter | Value |
|-----------|-------|
| Keep-alive | 60 seconds |
| QoS (publish) | 0 |
| QoS (subscribe) | 0 |
| Retain (state) | true |
| Retain (diagnostics) | false |
| Retain (discovery) | true |
| Clean session | true |

---

## Last Will and Testament (LWT)

**Topic:** `mw_motion_<id>/availability`

**Payload:** `offline`

**QoS:** 1

**Retain:** true

The broker automatically publishes this message if the sensor disconnects unexpectedly.

---

## Manual MQTT Testing

### Subscribe to All Sensor Topics

```bash
mosquitto_sub -h <broker> -u <user> -P <pass> -t "mw_motion_#" -v
```

### Publish a Command

```bash
mosquitto_pub -h <broker> -u <user> -P <pass> \
  -t "mw_motion_abc123/trip_delay/set" -m "5"
```

### View Discovery Messages

```bash
mosquitto_sub -h <broker> -u <user> -P <pass> \
  -t "homeassistant/#" -v | grep mw_motion
```

---

## Troubleshooting

### Discovery not working

1. Check discovery messages are published (subscribe to `homeassistant/#`)
2. Verify MQTT integration is configured in Home Assistant
3. Check Home Assistant logs for discovery errors

### State not updating

1. Subscribe to state topic and verify messages arrive
2. Check availability topic shows `online`
3. Verify retain flag is working

### Commands not received

1. Check sensor is subscribed (watch serial output)
2. Verify topic path is correct (case-sensitive)
3. Check payload is valid integer
