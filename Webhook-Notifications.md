# Webhook Notifications

Send HTTP notifications to external services when motion is detected. Use this to trigger phone notifications, home automation platforms, or custom applications.

## How It Works

When an alarm is triggered, the sensor sends an HTTP request (GET or POST) to your configured URL. You can use this with:

- Pushover, Pushbullet, Ntfy
- IFTTT webhooks
- Home Assistant webhooks
- Custom scripts or servers
- Node-RED
- Slack, Discord, Telegram bots

## Basic Configuration

1. Open the sensor's web interface: `http://<sensor-ip>/`
2. Go to **Settings**
3. Find the **HTTP Notifications** section

| Field | Description |
|-------|-------------|
| Notification URL | The webhook URL to call |
| Use GET | Send HTTP GET request |
| Use POST | Send HTTP POST request |

You can enable GET, POST, or both independently.

## Example: Ntfy.sh (Free Push Notifications)

[Ntfy](https://ntfy.sh) is a free, simple push notification service.

### Setup

1. Install the Ntfy app on your phone
2. Subscribe to a topic (e.g., `my-motion-sensor`)
3. In sensor Settings:
   - **URL**: `https://ntfy.sh/my-motion-sensor`
   - **Use POST**: ✓ Checked

### Test

1. Click **Test Notification**
2. You should receive a notification on your phone

## Example: Pushover

[Pushover](https://pushover.net) is a reliable notification service ($5 one-time).

### Setup

1. Create a Pushover account and get your User Key
2. Create an Application and get the API Token
3. In sensor Settings:
   - **URL**: `https://api.pushover.net/1/messages.json?token=YOUR_TOKEN&user=YOUR_USER&message=Motion+Detected`
   - **Use POST**: ✓ Checked

## Example: IFTTT

[IFTTT](https://ifttt.com) can connect to hundreds of services.

### Setup

1. Create an IFTTT account
2. Create a new Applet with Webhooks as trigger
3. Get your webhook URL from Settings → Webhooks
4. In sensor Settings:
   - **URL**: `https://maker.ifttt.com/trigger/motion_detected/with/key/YOUR_KEY`
   - **Use GET**: ✓ Checked

## Example: Home Assistant Webhook

Trigger automations in Home Assistant via webhook.

### Setup in Home Assistant

Add to `automations.yaml`:

```yaml
automation:
  - alias: "Motion Webhook Received"
    trigger:
      - platform: webhook
        webhook_id: motion_sensor_alert
        allowed_methods:
          - POST
          - GET
    action:
      - service: notify.mobile_app_your_phone
        data:
          title: "Motion Alert"
          message: "Motion detected by ESP32 sensor"
```

### Configure Sensor

- **URL**: `http://YOUR_HA_IP:8123/api/webhook/motion_sensor_alert`
- **Use POST**: ✓ Checked

## Example: Discord Webhook

Post to a Discord channel when motion is detected.

### Setup

1. In Discord, go to Server Settings → Integrations → Webhooks
2. Create a new webhook and copy the URL
3. In sensor Settings:
   - **URL**: `https://discord.com/api/webhooks/YOUR_WEBHOOK_URL`
   - **Use POST**: ✓ Checked

> Note: The sensor sends a simple POST; Discord expects JSON. For proper Discord messages, use a middleware like Node-RED or a serverless function.

## Example: Custom Server

Create your own endpoint to process notifications.

### Simple Python Server

```python
from flask import Flask, request
from datetime import datetime

app = Flask(__name__)

@app.route('/motion', methods=['GET', 'POST'])
def motion():
    print(f"[{datetime.now()}] Motion detected!")
    # Add your custom logic here
    return "OK", 200

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

Configure sensor:
- **URL**: `http://YOUR_SERVER_IP:5000/motion`
- **Use POST**: ✓ Checked

## Request Details

### GET Request

When GET is enabled, the sensor makes a request like:
```
GET /your/path HTTP/1.1
Host: your-server.com
```

### POST Request

When POST is enabled, the sensor makes a request like:
```
POST /your/path HTTP/1.1
Host: your-server.com
Content-Type: application/x-www-form-urlencoded
Content-Length: 0
```

> Note: The current implementation sends an empty POST body. If you need JSON data, use a middleware or the MQTT integration instead.

## Testing

1. Configure your URL
2. Click **Test Notification** button
3. Check that your endpoint receives the request
4. If successful, click **Save**

## Troubleshooting

### Notification not received

1. **Check URL**: Ensure it's complete with `http://` or `https://`
2. **Test manually**: Try the URL in a browser (for GET) or with curl
3. **Check network**: Ensure the sensor can reach the destination
4. **Check logs**: Some services have delivery logs

### HTTPS not working

The ESP32 has limited TLS/SSL support:
- Some HTTPS endpoints may fail due to certificate issues
- Try using HTTP if available
- Use a local proxy for problematic HTTPS endpoints

### Request timing out

1. The sensor has a 5-second timeout
2. Ensure your endpoint responds quickly
3. Slow endpoints may cause the sensor to miss subsequent events

## Best Practices

1. **Use HTTPS** when sending to external services
2. **Don't include secrets in URLs** if possible
3. **Rate limiting**: The sensor only triggers on alarm (not every motion event)
4. **Redundancy**: Enable both MQTT and webhooks for reliability
5. **Test thoroughly** before relying on notifications

## Next Steps

- [[Home Assistant Setup]] - Native integration via MQTT
- [[WLED Integration]] - Visual alerts
- [[API Usage Guide]] - Build custom integrations
