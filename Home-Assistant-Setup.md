# Home Assistant Setup

This guide walks you through setting up the ESP32 Microwave Motion Sensor with Home Assistant using MQTT Discovery.

## Prerequisites

- Home Assistant installed and running
- ESP32 motion sensor flashed and running
- Both devices on the same network

## Part 1: Install Mosquitto Broker Add-on

### Step 1: Open Add-on Store

1. In Home Assistant, click **Settings** in the sidebar
2. Click **Add-ons**
3. Click the **Add-on Store** button (bottom right)

### Step 2: Install Mosquitto

1. Search for "Mosquitto" in the search box
2. Click on **Mosquitto broker**
3. Click **Install**
4. Wait for installation to complete

### Step 3: Configure Mosquitto

1. After installation, click the **Configuration** tab
2. Choose an authentication method:

**Option A: Use Home Assistant Users (Recommended)**

Leave the default configuration. Any Home Assistant user can connect.

**Option B: Create Dedicated MQTT Users**

```yaml
logins:
  - username: mqtt_sensor
    password: your_secure_password_here
```

3. Click **Save**

### Step 4: Start Mosquitto

1. Go back to the **Info** tab
2. Toggle **Start on boot** to ON
3. Toggle **Watchdog** to ON
4. Click **Start**

## Part 2: Add MQTT Integration

1. Go to **Settings** → **Devices & Services**
2. Click **+ Add Integration**
3. Search for and select **MQTT**
4. Configure the connection:

| Field | Value |
|-------|-------|
| Broker | `core-mosquitto` |
| Port | `1883` |
| Username | Your HA username or `mqtt_sensor` |
| Password | Your password |

5. Click **Submit**

## Part 3: Configure the Motion Sensor

### Step 1: Access the Sensor's Web Interface

Navigate to `http://<sensor-ip>/` in your browser.

### Step 2: Configure MQTT Settings

1. Click **Settings** in the navigation bar
2. Scroll to **MQTT / Home Assistant** section
3. Fill in:

| Field | Value |
|-------|-------|
| Enable MQTT | ✓ Check |
| Broker Host | Your Home Assistant IP (e.g., `192.168.1.100`) |
| Port | `1883` |
| Username | Same as Part 2 |
| Password | Same as Part 2 |
| Use TLS | Leave unchecked |
| Device Name | Custom name (e.g., "Living Room Motion") |

4. Click **Save**

## Part 4: Verify in Home Assistant

1. Go to **Settings** → **Devices & Services** → **MQTT**
2. Click **devices**
3. Your motion sensor should appear

### Available Entities

**Binary Sensor:**
- Motion (on/off)

**Sensors:**
- WiFi Signal (dBm)
- Uptime
- Free Heap
- Alarm Count
- Motion Count
- Filter Level
- IP Address

**Controls:**
- Trip Delay (number)
- Clear Timeout (number)
- Filter Threshold (number)

## Testing

### Test Motion Detection
1. Watch the Motion entity in Home Assistant
2. Trigger motion near the sensor
3. Entity should change to `on`, then back to `off` after clear timeout

### Test Remote Control
1. Change "Trip Delay" in Home Assistant
2. Verify the value updates on the sensor's Settings page

## Example Automations

### Turn on lights when motion detected

```yaml
automation:
  - alias: "Motion - Turn On Lights"
    trigger:
      - platform: state
        entity_id: binary_sensor.microwave_motion_sensor_motion
        to: "on"
    action:
      - service: light.turn_on
        target:
          entity_id: light.living_room
```

### Send notification at night

```yaml
automation:
  - alias: "Night Motion Alert"
    trigger:
      - platform: state
        entity_id: binary_sensor.microwave_motion_sensor_motion
        to: "on"
    condition:
      - condition: time
        after: "23:00:00"
        before: "06:00:00"
    action:
      - service: notify.mobile_app_your_phone
        data:
          title: "Motion Detected"
          message: "Motion detected!"
```

### Adjust sensitivity by time of day

```yaml
automation:
  - alias: "Increase Sensitivity at Night"
    trigger:
      - platform: time
        at: "22:00:00"
    action:
      - service: number.set_value
        target:
          entity_id: number.microwave_motion_sensor_filter_threshold
        data:
          value: 30
```

## Troubleshooting

### Sensor not appearing

1. Verify Mosquitto is running (Settings → Add-ons)
2. Check sensor's Diagnostics page for MQTT status
3. Verify credentials match exactly

### Motion not updating

1. Check sensor's web interface shows motion detection working
2. Use MQTT Explorer to verify messages are being published
3. Subscribe to `mw_motion_#` to see all sensor topics

### Shows "Unavailable"

1. Check sensor is powered and connected to WiFi
2. Keepalive is 60 seconds, so wait up to 90 seconds
3. Check WiFi signal strength on Diagnostics page

## Next Steps

- [[WLED Integration]] - Add visual alerts
- [[Tuning Sensitivity]] - Optimize for your environment
- [[MQTT Reference]] - Full MQTT topic documentation
