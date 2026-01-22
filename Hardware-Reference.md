# Hardware Reference

Technical specifications for the ESP32 Microwave Motion Sensor hardware.

## Components

### ESP32-WROOM-32

| Specification | Value |
|---------------|-------|
| Processor | Dual-core Xtensa LX6 @ 240 MHz |
| RAM | 520 KB SRAM |
| Flash | 4 MB (typical) |
| WiFi | 802.11 b/g/n, 2.4 GHz |
| Bluetooth | BT 4.2 + BLE |
| Operating Voltage | 3.3V |
| Input Voltage (VIN) | 5V (via USB or VIN pin) |

### RCWL-0516

| Specification | Value |
|---------------|-------|
| Operating Frequency | 3.18 GHz (ISM band) |
| Operating Voltage | 4-28V DC |
| Operating Current | ~3 mA |
| Detection Range | 5-7 meters (typical) |
| Detection Angle | ~360° (omnidirectional) |
| Output | Digital HIGH (3.3V) when motion |
| Output Duration | ~2-3 seconds per trigger |
| Dimensions | 36mm x 18mm |

---

## Pin Connections

### Standard Wiring

| RCWL-0516 | ESP32 | Function |
|-----------|-------|----------|
| VIN | VIN (5V) | Power |
| GND | GND | Ground |
| OUT | GPIO 13 | Signal |
| 3V3 | (NC) | Not connected |

### ESP32 Pin Details

| Pin | GPIO | Function | Notes |
|-----|------|----------|-------|
| VIN | - | 5V Power Input | From USB |
| GND | - | Ground | Common ground |
| D13 | GPIO 13 | Sensor Input | Internal pull-down |
| D2 | GPIO 2 | Built-in LED | Active HIGH |

---

## GPIO Pin Alternatives

If GPIO 13 is unavailable, these pins are recommended:

| GPIO | Safe | Notes |
|------|------|-------|
| 14 | Yes | Good alternative |
| 27 | Yes | Good alternative |
| 26 | Yes | Good alternative |
| 25 | Yes | Good alternative |
| 33 | Yes | Good alternative |
| 32 | Yes | Good alternative |

**Avoid these pins:**

| GPIO | Reason |
|------|--------|
| 0 | Boot mode (strapping pin) |
| 2 | Boot mode + built-in LED |
| 12 | Boot mode (strapping pin) |
| 15 | Boot mode (strapping pin) |
| 6-11 | Connected to flash memory |
| 34, 35, 36, 39 | Input only (no internal pull-up/down) |

---

## Power Requirements

### Operating Current

| State | Current |
|-------|---------|
| Idle (WiFi connected) | ~80 mA |
| Active (WiFi + processing) | ~150 mA |
| Peak (WiFi transmission) | ~300 mA |

### Recommended Power Supply

| Specification | Minimum | Recommended |
|---------------|---------|-------------|
| Voltage | 5V | 5V |
| Current | 500 mA | 1 A |
| Type | USB adapter | Quality USB adapter |

### Power via VIN Pin

- Input range: 5V-12V (7V-12V preferred for onboard regulator)
- ESP32 DevKit has onboard 3.3V regulator
- RCWL-0516 accepts 4-28V

---

## Electrical Characteristics

### Sensor Output

| Parameter | Value |
|-----------|-------|
| HIGH voltage | 3.3V (typical) |
| LOW voltage | 0V |
| Output type | Push-pull |
| Rise time | < 1 ms |

### ESP32 Input

| Parameter | Value |
|-----------|-------|
| Input voltage range | 0-3.3V |
| Input impedance | High (CMOS) |
| Internal pull-down | Enabled in firmware |
| Threshold | ~1.6V |

---

## Sensor Characteristics

### Detection Pattern

```
        ┌──────────────────────┐
        │                      │
        │     ~360° Coverage   │
        │          ●           │ ← Sensor
        │         /│\          │
        │        / │ \         │
        │       /  │  \        │
        │      /   │   \       │
        │     5-7 meters       │
        │                      │
        └──────────────────────┘
```

### Detection Capabilities

| Can Detect | Cannot Detect |
|------------|---------------|
| Walking humans | Stationary objects |
| Running | Very slow movement |
| Arm waving | Movement behind thick metal |
| Through thin walls | Through water/concrete |
| Through plastic | |
| Through fabric | |

### Environmental Factors

| Factor | Effect |
|--------|--------|
| Temperature | Minimal effect |
| Humidity | Minimal effect |
| Lighting | No effect |
| Rain | May reduce range slightly |

---

## Physical Dimensions

### ESP32 DevKit V1

- Length: 55 mm
- Width: 28 mm
- Height: 10 mm (without headers)

### RCWL-0516

- Length: 36 mm
- Width: 18 mm
- Height: 8 mm

---

## Enclosure Considerations

### Materials

| Material | RF Transparent | Notes |
|----------|----------------|-------|
| Plastic (ABS, PLA) | Yes | Ideal for enclosure |
| Wood | Mostly | May attenuate slightly |
| Glass | Yes | Good for windows |
| Metal | No | Blocks/reflects radar |
| Concrete | Partially | Significant attenuation |

### Placement Guidelines

1. **Face detection area** - Orient sensor toward monitored space
2. **Avoid metal nearby** - Keep 10+ cm from metal objects
3. **ESP32 antenna** - Don't obstruct WiFi antenna
4. **Ventilation** - Allow airflow for heat dissipation
5. **Mounting height** - 1-2 meters typical

---

## Interference Sources

| Source | Effect | Mitigation |
|--------|--------|------------|
| Fluorescent lights | False triggers | Increase filter threshold |
| Motors | False triggers | Distance, shielding |
| Microwave ovens | Strong interference | Distance |
| WiFi routers | Possible | Distance |
| Other radar sensors | Possible | Separation |

---

## Firmware Memory Usage

| Resource | Used | Maximum | Percentage |
|----------|------|---------|------------|
| Flash (program) | ~1.2 MB | 1.3 MB | 92% |
| RAM (dynamic) | ~50 KB | 327 KB | 15% |

---

## Operating Conditions

| Parameter | Minimum | Maximum |
|-----------|---------|---------|
| Operating Temperature | -10°C | 60°C |
| Storage Temperature | -20°C | 80°C |
| Humidity | 0% | 90% (non-condensing) |

---

## Schematic

See the [Wiring Diagram](https://github.com/miswired/esp32-radar/blob/main/docs/hardware/wiring-diagram.svg) for visual reference.

For detailed wiring instructions, see the [Wiring Guide](https://github.com/miswired/esp32-radar/blob/main/docs/hardware/WIRING.md).
