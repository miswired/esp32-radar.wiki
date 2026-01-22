# Updating Firmware

Keep your motion sensor up to date with the latest features and bug fixes.

## Before You Update

### Backup Your Settings

Note your current configuration:
1. Open the Settings page
2. Screenshot or write down:
   - WiFi credentials (if you'll re-flash credentials.h)
   - Trip Delay, Clear Timeout, Filter Threshold
   - Notification URLs
   - MQTT settings
   - WLED settings

> **Note:** Most settings are stored in NVS (non-volatile storage) and survive firmware updates. WiFi credentials in `credentials.h` must be re-configured if you're compiling from scratch.

### Check Current Version

1. Go to the **About** page in the web interface
2. Note the current stage/version

## Update Methods

### Method 1: Arduino CLI (Recommended)

#### Step 1: Get Latest Code

```bash
cd /path/to/esp32-radar
git pull origin main
```

Or if you don't have the repo:

```bash
git clone https://github.com/miswired/esp32-radar.git
cd esp32-radar
```

#### Step 2: Update Libraries

```bash
arduino-cli lib install ArduinoJson@7.4.2 PubSubClient@2.8
```

#### Step 3: Configure Credentials

If `credentials.h` doesn't exist:

```bash
cd firmware
cp credentials.h.example credentials.h
# Edit credentials.h with your WiFi details
```

#### Step 4: Compile

```bash
arduino-cli compile --fqbn esp32:esp32:esp32 firmware
```

#### Step 5: Upload

```bash
arduino-cli upload --fqbn esp32:esp32:esp32 -p /dev/ttyUSB0 firmware
```

#### Step 6: Verify

1. Open serial monitor: `arduino-cli monitor -p /dev/ttyUSB0 -c baudrate=115200`
2. Verify the sensor boots and connects to WiFi
3. Check the web interface works

### Method 2: Arduino IDE

1. Open Arduino IDE
2. Open `firmware/firmware.ino`
3. Select board: **ESP32 Dev Module**
4. Select port: Your ESP32's serial port
5. Click **Upload**

### Method 3: Platform.io

If you prefer Platform.io:

```bash
cd firmware
pio run --target upload
```

## Post-Update Checklist

- [ ] Web interface loads at `http://<ip>/`
- [ ] Dashboard shows correct status
- [ ] Settings page loads with your saved values
- [ ] Motion detection works (wave your hand, check LED)
- [ ] MQTT reconnects (if configured)
- [ ] WLED triggers (if configured)
- [ ] Webhooks fire (if configured)

## Troubleshooting Updates

### Upload fails

1. **Press the BOOT button** on ESP32 while uploading
2. Try a different USB cable (data cable, not charge-only)
3. Check serial port permissions (Linux: `sudo usermod -a -G dialout $USER`)

### WiFi won't connect after update

1. Verify `credentials.h` has correct SSID/password
2. ESP32 only supports 2.4GHz WiFi
3. Try power cycling the device

### Settings are lost

If a major update changes the NVS schema:
1. Settings may reset to defaults
2. Re-enter your configuration in the Settings page
3. This is rare and noted in release notes

### MQTT won't reconnect

1. Check MQTT credentials in Settings
2. Verify broker is running
3. Check serial output for connection errors
4. May need to re-enter password (passwords aren't migrated for security)

### Device in boot loop

1. Monitor serial output to identify the error
2. Try erasing flash and re-uploading:
   ```bash
   esptool.py --port /dev/ttyUSB0 erase_flash
   arduino-cli upload --fqbn esp32:esp32:esp32 -p /dev/ttyUSB0 firmware
   ```
3. After erase, all settings will need reconfiguration

## Checking for Updates

### GitHub Releases

Check [GitHub Releases](https://github.com/miswired/esp32-radar/releases) for:
- New versions
- Changelog
- Migration notes

### Git Status

If you cloned the repo:

```bash
cd esp32-radar
git fetch
git log HEAD..origin/main --oneline
```

This shows commits you don't have yet.

## Rolling Back

If an update causes problems:

```bash
# Find previous commit
git log --oneline -10

# Checkout previous version
git checkout abc1234

# Recompile and upload
arduino-cli compile --fqbn esp32:esp32:esp32 firmware
arduino-cli upload --fqbn esp32:esp32:esp32 -p /dev/ttyUSB0 firmware
```

Then report the issue on GitHub.

## Next Steps

- [GitHub Issues](https://github.com/miswired/esp32-radar/issues) - Report problems
- [[Getting Started]] - Fresh installation guide
- [[Tuning Sensitivity]] - Re-tune after updates
