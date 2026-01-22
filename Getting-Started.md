# Getting Started

This tutorial guides you through building your ESP32 Microwave Motion Sensor from scratch.

## What You'll Need

### Required Hardware

| Component | Description | Approx. Cost |
|-----------|-------------|--------------|
| ESP32 DevKit | ESP32-WROOM-32 development board | $5-15 |
| RCWL-0516 | Microwave radar motion sensor | $1-3 |
| Jumper Wires | 3x Female-to-female wires | $2-5 (pack) |
| USB Cable | Micro-USB or USB-C (matches your ESP32) | Usually included |

**Total cost: $8-23**

### Required Software

- [Arduino CLI](https://arduino.github.io/arduino-cli/) or [Arduino IDE](https://www.arduino.cc/en/software)
- A web browser
- A terminal/command prompt

## Step 1: Wire the Components

Connect the RCWL-0516 sensor to the ESP32 using three wires:

```
RCWL-0516          ESP32
─────────          ─────
VIN       ──────►  VIN (5V)
GND       ──────►  GND
OUT       ──────►  GPIO 13
```

### Wiring Diagram

![Wiring Diagram](https://raw.githubusercontent.com/miswired/esp32-radar/main/docs/hardware/wiring-diagram.svg)

### Pin Details

| RCWL-0516 Pin | ESP32 Pin | Wire Color (suggested) |
|---------------|-----------|------------------------|
| VIN | VIN (5V) | Red |
| GND | GND | Black |
| OUT | GPIO 13 | Green/Yellow |

> **Note:** The RCWL-0516's 3V3 pin is not used and should be left unconnected.

## Step 2: Install Arduino CLI

If you don't have Arduino CLI installed:

**Linux:**
```bash
curl -fsSL https://raw.githubusercontent.com/arduino/arduino-cli/master/install.sh | sh
```

**macOS:**
```bash
brew install arduino-cli
```

**Windows:**
Download from [Arduino CLI releases](https://github.com/arduino/arduino-cli/releases)

## Step 3: Install ESP32 Board Support

```bash
# Add ESP32 board URL
arduino-cli config init
arduino-cli config add board_manager.additional_urls https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json

# Install ESP32 platform
arduino-cli core update-index
arduino-cli core install esp32:esp32
```

## Step 4: Install Required Libraries

```bash
arduino-cli lib install ArduinoJson@7.4.2 PubSubClient@2.8
```

## Step 5: Download the Firmware

```bash
git clone https://github.com/miswired/esp32-radar.git
cd esp32-radar
```

## Step 6: Configure WiFi Credentials

```bash
cd firmware
cp credentials.h.example credentials.h
```

Edit `credentials.h` with your WiFi details:

```cpp
const char* WIFI_SSID = "YourWiFiName";
const char* WIFI_PASSWORD = "YourWiFiPassword";
```

## Step 7: Compile the Firmware

```bash
arduino-cli compile --fqbn esp32:esp32:esp32 firmware
```

You should see output like:
```
Sketch uses 1213695 bytes (92%) of program storage space.
Global variables use 49688 bytes (15%) of dynamic memory.
```

## Step 8: Upload to ESP32

1. Connect your ESP32 to your computer via USB
2. Find the serial port:
   - **Linux:** `/dev/ttyUSB0` or `/dev/ttyACM0`
   - **macOS:** `/dev/cu.usbserial-*`
   - **Windows:** `COM3`, `COM4`, etc.

3. Upload:
```bash
arduino-cli upload --fqbn esp32:esp32:esp32 -p /dev/ttyUSB0 firmware
```

## Step 9: First Boot

1. Open the serial monitor:
```bash
arduino-cli monitor -p /dev/ttyUSB0 -c baudrate=115200
```

2. You should see output like:
```
ESP32 Microwave Motion Sensor
Connecting to WiFi...
Connected! IP: 192.168.1.100
Web server started
```

3. Note the IP address shown.

## Step 10: Access the Web Interface

1. Open a web browser
2. Navigate to `http://<IP-ADDRESS>/` (use the IP from Step 9)
3. You should see the motion sensor dashboard

![Dashboard Screenshot](https://github.com/miswired/esp32-radar/wiki/images/dashboard.png)

## Congratulations!

Your ESP32 Microwave Motion Sensor is now running! The built-in LED on the ESP32 will light up when motion is detected.

## Next Steps

- [[Your First Detection]] - Learn to interpret the sensor's output
- [[Home Assistant Setup]] - Integrate with Home Assistant
- [[Tuning Sensitivity]] - Adjust for your environment

## Troubleshooting

### Upload fails with "Permission denied"
**Linux:** Add yourself to the dialout group:
```bash
sudo usermod -a -G dialout $USER
# Log out and back in
```

### WiFi won't connect
- Verify SSID and password in `credentials.h`
- Ensure your router is using 2.4GHz (ESP32 doesn't support 5GHz)
- Check that the ESP32 is within range

### Serial monitor shows garbage
- Ensure baud rate is set to 115200
- Try a different USB cable (some are charge-only)

### Compilation errors
- Verify library versions: ArduinoJson 7.4.2, PubSubClient 2.8
- Ensure ESP32 board support is installed

See [[Troubleshooting]] for more solutions.
