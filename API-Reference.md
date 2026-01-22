# API Reference

Complete REST API documentation for the ESP32 Microwave Motion Sensor.

## Base URL

```
http://<device-ip>/
```

## Authentication

Some endpoints require authentication via API key:

```
X-API-Key: your-api-key-here
```

Generate an API key in the Settings page of the web interface.

---

## Status Endpoints

### GET /status

Get current motion status and statistics.

**Authentication:** Not required

**Response:**

```json
{
  "state": "IDLE",
  "motion": false,
  "alarmCount": 42,
  "motionCount": 156,
  "uptime": 3600,
  "uptimeFormatted": "1h 0m 0s",
  "rssi": -45
}
```

| Field | Type | Description |
|-------|------|-------------|
| state | string | Current state: IDLE, MOTION_DETECTED, ALARM_ACTIVE, ALARM_CLEARING |
| motion | boolean | Raw sensor reading (true = motion detected) |
| alarmCount | integer | Total alarm events since boot |
| motionCount | integer | Total motion events since boot |
| uptime | integer | Seconds since boot |
| uptimeFormatted | string | Human-readable uptime |
| rssi | integer | WiFi signal strength in dBm |

---

### GET /diagnostics

Get detailed system diagnostics.

**Authentication:** Not required

**Response:**

```json
{
  "freeHeap": 245760,
  "minFreeHeap": 220000,
  "uptime": 3600,
  "uptimeFormatted": "1h 0m 0s",
  "rssi": -45,
  "alarmCount": 42,
  "motionCount": 156,
  "filterLevel": 0.15,
  "ipAddress": "192.168.1.100",
  "macAddress": "AA:BB:CC:DD:EE:FF",
  "mqttConnected": true,
  "eventLog": [
    {"time": 3595, "event": "ALARM_CLEARED"},
    {"time": 3550, "event": "ALARM_ACTIVE"}
  ]
}
```

| Field | Type | Description |
|-------|------|-------------|
| freeHeap | integer | Available heap memory in bytes |
| minFreeHeap | integer | Minimum free heap since boot |
| filterLevel | float | Current adaptive filter value (0.0-1.0) |
| ipAddress | string | Device IP address |
| macAddress | string | Device MAC address |
| mqttConnected | boolean | MQTT connection status |
| eventLog | array | Recent events (newest first) |

---

## Configuration Endpoints

### GET /config

Get all configuration values.

**Authentication:** Required

**Response:**

```json
{
  "tripDelay": 2,
  "clearTimeout": 30,
  "filterThreshold": 50,
  "filterWindow": 500,
  "notifyUrl": "https://example.com/webhook",
  "useGet": true,
  "usePost": false,
  "wledEnabled": false,
  "wledUrl": "",
  "wledPayload": "",
  "mqttEnabled": true,
  "mqttHost": "192.168.1.100",
  "mqttPort": 1883,
  "mqttUser": "mqtt_user",
  "mqttUseTls": false,
  "mqttDeviceName": "Microwave Motion Sensor",
  "mqttDeviceId": "mw_motion_abc123",
  "mqttConnected": true,
  "ipAddress": "192.168.1.100",
  "hasWebPassword": true,
  "hasApiKey": true
}
```

> Note: Passwords are never returned in API responses.

---

### POST /config

Update configuration values.

**Authentication:** Required

**Content-Type:** application/json

**Request Body:**

```json
{
  "tripDelay": 3,
  "clearTimeout": 45,
  "filterThreshold": 60
}
```

Only include fields you want to change. All fields are optional.

**Configurable Fields:**

| Field | Type | Range | Description |
|-------|------|-------|-------------|
| tripDelay | integer | 0-30 | Trip delay in seconds |
| clearTimeout | integer | 1-300 | Clear timeout in seconds |
| filterThreshold | integer | 0-100 | Filter threshold percentage |
| filterWindow | integer | 100-5000 | Filter window in milliseconds |
| notifyUrl | string | - | Webhook notification URL |
| useGet | boolean | - | Enable GET notifications |
| usePost | boolean | - | Enable POST notifications |
| wledEnabled | boolean | - | Enable WLED integration |
| wledUrl | string | - | WLED JSON API URL |
| wledPayload | string | - | JSON payload for WLED |
| mqttEnabled | boolean | - | Enable MQTT |
| mqttHost | string | - | MQTT broker hostname/IP |
| mqttPort | integer | 1-65535 | MQTT broker port |
| mqttUser | string | - | MQTT username |
| mqttPass | string | - | MQTT password (or "__CLEAR__" to remove) |
| mqttUseTls | boolean | - | Enable TLS for MQTT |
| mqttDeviceName | string | - | Device name in Home Assistant |

**Response:**

```json
{
  "success": true,
  "message": "Configuration saved"
}
```

---

## Control Endpoints

### POST /reset-counters

Reset alarm and motion counters to zero.

**Authentication:** Required

**Response:**

```json
{
  "success": true,
  "message": "Counters reset"
}
```

---

### POST /factory-reset

Reset all settings to factory defaults.

**Authentication:** Required

**Response:**

```json
{
  "success": true,
  "message": "Factory reset complete. Rebooting..."
}
```

> Warning: This clears all settings including WiFi credentials stored in NVS.

---

### POST /reboot

Reboot the device.

**Authentication:** Required

**Response:**

```json
{
  "success": true,
  "message": "Rebooting..."
}
```

---

## Authentication Endpoints

### POST /login

Authenticate with web password.

**Content-Type:** application/x-www-form-urlencoded

**Request Body:**

```
password=your-password
```

**Response (Success):**

Sets session cookie and returns:
```json
{
  "success": true
}
```

**Response (Failure):**

```json
{
  "success": false,
  "message": "Invalid password"
}
```

---

### POST /logout

End current session.

**Response:**

```json
{
  "success": true
}
```

---

### POST /generate-api-key

Generate a new API key.

**Authentication:** Required (web session)

**Response:**

```json
{
  "success": true,
  "apiKey": "a1b2c3d4e5f6..."
}
```

> Note: Store this key securely. It cannot be retrieved later.

---

## Error Responses

All endpoints may return error responses:

```json
{
  "error": "Error Type",
  "message": "Detailed error message"
}
```

**HTTP Status Codes:**

| Code | Meaning |
|------|---------|
| 200 | Success |
| 400 | Bad Request (invalid parameters) |
| 401 | Unauthorized (missing or invalid authentication) |
| 404 | Not Found |
| 429 | Too Many Requests (rate limited) |
| 500 | Internal Server Error |

---

## CORS Headers

All API responses include CORS headers:

```
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET, POST, OPTIONS
Access-Control-Allow-Headers: X-API-Key, Content-Type
```

---

## Rate Limiting

- `/status` and `/diagnostics`: No limit
- Authenticated endpoints: 10 requests/minute
- Failed authentication: Throttled after 5 consecutive failures
