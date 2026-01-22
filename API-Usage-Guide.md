# API Usage Guide

The motion sensor provides a REST API for querying status, changing configuration, and integrating with custom applications.

## Quick Start

Get current status:
```bash
curl http://<sensor-ip>/status
```

Response:
```json
{
  "state": "IDLE",
  "motion": false,
  "alarmCount": 42,
  "motionCount": 156,
  "uptime": 3600,
  "rssi": -45
}
```

## Authentication

Some endpoints require authentication. Two methods are available:

### API Key Authentication

1. Generate an API key via the Settings page
2. Include in requests:

```bash
curl -H "X-API-Key: your-api-key" http://<sensor-ip>/config
```

### Session Authentication

1. Log in via the web interface
2. Browser stores session cookie automatically
3. API calls from browser include cookie

## Common Use Cases

### Monitor Motion Status

Poll status periodically:

```python
import requests
import time

while True:
    r = requests.get('http://192.168.1.100/status')
    data = r.json()

    if data['state'] == 'ALARM_ACTIVE':
        print('Motion detected!')

    time.sleep(1)
```

### Change Settings Programmatically

```python
import requests

# Update trip delay to 5 seconds
response = requests.post(
    'http://192.168.1.100/config',
    headers={'X-API-Key': 'your-api-key'},
    json={'tripDelay': 5}
)

if response.ok:
    print('Settings updated')
```

### Get Diagnostic Information

```bash
curl http://<sensor-ip>/diagnostics
```

Response includes memory, event history, and system health.

### Reset Alarm Count

```bash
curl -X POST http://<sensor-ip>/reset-counters \
  -H "X-API-Key: your-api-key"
```

## JavaScript Example

Fetch motion status from a web page:

```javascript
async function checkMotion() {
  const response = await fetch('http://192.168.1.100/status');
  const data = await response.json();

  document.getElementById('status').textContent =
    data.motion ? 'Motion Detected!' : 'No Motion';
}

// Check every second
setInterval(checkMotion, 1000);
```

## Node.js Integration

```javascript
const http = require('http');

function getStatus() {
  return new Promise((resolve, reject) => {
    http.get('http://192.168.1.100/status', (res) => {
      let data = '';
      res.on('data', chunk => data += chunk);
      res.on('end', () => resolve(JSON.parse(data)));
    }).on('error', reject);
  });
}

// Usage
getStatus().then(status => {
  console.log('Current state:', status.state);
  console.log('Motion:', status.motion);
});
```

## Home Assistant REST Integration

If you prefer REST over MQTT:

```yaml
# configuration.yaml
sensor:
  - platform: rest
    resource: http://192.168.1.100/status
    name: "Motion Sensor Status"
    value_template: "{{ value_json.state }}"
    scan_interval: 5

binary_sensor:
  - platform: rest
    resource: http://192.168.1.100/status
    name: "Motion Detected"
    value_template: "{{ value_json.motion }}"
    device_class: motion
```

## Error Handling

API errors return JSON with error details:

```json
{
  "error": "Unauthorized",
  "message": "API key required"
}
```

Common HTTP status codes:

| Code | Meaning |
|------|---------|
| 200 | Success |
| 400 | Bad request (invalid parameters) |
| 401 | Unauthorized (missing/invalid API key) |
| 404 | Endpoint not found |
| 500 | Server error |

## Rate Limiting

- Status endpoint: No limit (designed for polling)
- Config endpoints: 10 requests/minute when authenticated
- Failed auth attempts: Throttled after 5 failures

## CORS Support

The API includes CORS headers allowing browser-based applications:

```
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET, POST, OPTIONS
Access-Control-Allow-Headers: X-API-Key, Content-Type
```

## Next Steps

- [[API Reference]] - Complete endpoint documentation
- [[MQTT Reference]] - Real-time updates via MQTT
- [[Home Assistant Setup]] - Full Home Assistant integration
