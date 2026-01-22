# Reference

Reference documentation provides **technical descriptions** of the system. Use these pages when you need to look up specific details.

## API & Integration

### [[API Reference]]
Complete REST API documentation including all endpoints, parameters, and response formats.

### [[MQTT Reference]]
MQTT topic structure, payload formats, and Home Assistant Discovery messages.

## Configuration

### [[Configuration Reference]]
All configuration options, their defaults, valid ranges, and effects.

### [[Hardware Reference]]
Hardware specifications, pinouts, and electrical characteristics.

## Quick Reference Tables

### REST Endpoints

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/status` | GET | No | Current state and statistics |
| `/config` | GET | Yes | All configuration values |
| `/config` | POST | Yes | Update configuration |
| `/diagnostics` | GET | No | System diagnostics |
| `/reset-counters` | POST | Yes | Reset alarm/motion counters |

### MQTT Topics

| Topic | Direction | Description |
|-------|-----------|-------------|
| `mw_motion_<id>/motion/state` | Publish | Motion state (ON/OFF) |
| `mw_motion_<id>/diagnostics` | Publish | All diagnostic values |
| `mw_motion_<id>/availability` | Publish | Online/offline status |
| `mw_motion_<id>/trip_delay/set` | Subscribe | Set trip delay |

### GPIO Pins

| Function | Pin | Notes |
|----------|-----|-------|
| Sensor Input | GPIO 13 | RCWL-0516 OUT signal |
| Built-in LED | GPIO 2 | Status indicator |
| Power Input | VIN | 5V from USB |

### State Machine

| State | Description |
|-------|-------------|
| IDLE | No motion, monitoring |
| MOTION_DETECTED | Motion seen, waiting for trip delay |
| ALARM_ACTIVE | Alarm triggered, LED on |
| ALARM_CLEARING | No motion, waiting for clear timeout |
