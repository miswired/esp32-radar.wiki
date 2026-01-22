# Architecture Overview

Understanding the system architecture helps you troubleshoot issues, extend functionality, and contribute to development.

## System Layers

```
┌─────────────────────────────────────────────────────────────────┐
│                        External Services                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │ Home         │  │ WLED         │  │ Webhook              │  │
│  │ Assistant    │  │ Devices      │  │ Services             │  │
│  └──────┬───────┘  └──────┬───────┘  └──────────┬───────────┘  │
│         │                 │                      │              │
│         │ MQTT            │ HTTP                 │ HTTP         │
│         ▼                 ▼                      ▼              │
├─────────────────────────────────────────────────────────────────┤
│                      Network Layer                               │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                       WiFi (2.4 GHz)                      │  │
│  └──────────────────────────────────────────────────────────┘  │
├─────────────────────────────────────────────────────────────────┤
│                      Application Layer                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │ Web Server   │  │ MQTT Client  │  │ Notification Engine  │  │
│  │ (Dashboard,  │  │ (PubSub,     │  │ (Webhooks,           │  │
│  │  API, Pages) │  │  Discovery)  │  │  WLED)               │  │
│  └──────┬───────┘  └──────┬───────┘  └──────────┬───────────┘  │
│         │                 │                      │              │
│         └────────────────┬┴──────────────────────┘              │
│                          │                                       │
├──────────────────────────┼───────────────────────────────────────┤
│                    Core Logic Layer                              │
│         ┌────────────────┴────────────────┐                     │
│         │                                  │                     │
│  ┌──────┴───────┐  ┌──────────────┐  ┌────┴─────────────────┐  │
│  │ State        │  │ Adaptive     │  │ Configuration        │  │
│  │ Machine      │  │ Filter       │  │ Manager (NVS)        │  │
│  └──────┬───────┘  └──────┬───────┘  └──────────────────────┘  │
│         │                 │                                      │
├─────────┼─────────────────┼──────────────────────────────────────┤
│         │    Hardware Abstraction Layer                          │
│         │                 │                                      │
│  ┌──────┴───────┐  ┌──────┴───────┐                             │
│  │ GPIO Driver  │  │ LED Driver   │                             │
│  └──────┬───────┘  └──────┬───────┘                             │
│         │                 │                                      │
├─────────┼─────────────────┼──────────────────────────────────────┤
│         │    Hardware Layer                                      │
│         ▼                 ▼                                      │
│  ┌─────────────┐   ┌─────────────┐                              │
│  │ RCWL-0516   │   │ Built-in    │                              │
│  │ Sensor      │   │ LED         │                              │
│  └─────────────┘   └─────────────┘                              │
└─────────────────────────────────────────────────────────────────┘
```

## Component Details

### State Machine

The core of motion detection logic:

```
      ┌────────────────────────────────────────────────────┐
      │                                                    │
      │   ┌──────┐     motion      ┌─────────────────┐   │
      │   │ IDLE │ ───────────────►│ MOTION_DETECTED │   │
      │   └──────┘                  └────────┬────────┘   │
      │       ▲                              │            │
      │       │                        trip delay        │
      │       │                        expires           │
      │       │                              ▼            │
      │       │                    ┌─────────────────┐   │
      │       │                    │  ALARM_ACTIVE   │◄┐ │
      │       │                    └────────┬────────┘ │ │
      │       │                             │          │ │
      │       │                      no motion         │ │
      │       │                             ▼          │ │
      │       │                    ┌─────────────────┐ │ │
      │       └────────────────────│ ALARM_CLEARING  │─┘ │
      │         clear timeout      └─────────────────┘   │
      │         expires                                   │
      └────────────────────────────────────────────────────┘
```

**State Transitions:**

| From | To | Trigger |
|------|----|---------|
| IDLE | MOTION_DETECTED | Sensor HIGH |
| MOTION_DETECTED | IDLE | Sensor LOW (before trip delay) |
| MOTION_DETECTED | ALARM_ACTIVE | Trip delay expires |
| ALARM_ACTIVE | ALARM_CLEARING | Sensor LOW |
| ALARM_CLEARING | ALARM_ACTIVE | Sensor HIGH |
| ALARM_CLEARING | IDLE | Clear timeout expires |

### Adaptive Filter

Reduces false positives by tracking motion history:

```
Raw Signal:    ████░░████░░░███░░████████░░░░██░░
                │                   │
                ▼                   ▼
Filter:     ▁▂▄▆█▆▄▂▁▁▂▄▆▄▂▁▂▄▆██████▆▄▂▁▁▂▁
                                   │
                                   ▼
Threshold:  ─────────────────█████████────────
                              ↑
                         Alarm triggered
```

The filter computes a moving average over the filter window, and only triggers when the average exceeds the threshold.

### Web Server

Built on ESP32's WiFiServer with custom routing:

- **Static pages:** Dashboard, Settings, Diagnostics, API docs, About
- **REST API:** JSON endpoints for integration
- **Authentication:** Session cookies + API keys

### MQTT Client

Uses PubSubClient library:

- **Discovery:** Publishes Home Assistant auto-discovery messages
- **State:** Publishes motion state changes immediately
- **Diagnostics:** Publishes system stats every 60 seconds
- **Commands:** Subscribes to setting change requests
- **LWT:** Broker notifies HA when sensor goes offline

### Configuration Manager

Persistent storage using ESP32 NVS:

- Settings survive power cycles
- Factory reset clears all data
- Passwords stored as hashes
- API keys stored encrypted

## Data Flow

### Motion Detection Flow

```
Sensor → GPIO Read → Debounce → Filter → State Machine → Actions
                                              │
                                              ├──► LED Update
                                              ├──► MQTT Publish
                                              ├──► Webhook Send
                                              └──► WLED Trigger
```

### Configuration Change Flow

```
Web UI / API / MQTT
        │
        ▼
 Validate Input
        │
        ▼
 Update Runtime Config
        │
        ▼
 Save to NVS
        │
        ▼
 Apply Changes (e.g., reconnect MQTT)
```

## Memory Layout

### Flash (Program Storage)

| Section | Size | Contents |
|---------|------|----------|
| Bootloader | 32 KB | ESP32 bootloader |
| Partition Table | 4 KB | Flash layout |
| NVS | 16 KB | Configuration storage |
| Application | ~1.2 MB | Firmware code + HTML |
| OTA | ~1.2 MB | Reserved for OTA updates |

### RAM (Dynamic Memory)

| Usage | Approximate Size |
|-------|-----------------|
| WiFi stack | 40 KB |
| Web server | 10 KB |
| MQTT client | 5 KB |
| JSON buffers | 4 KB |
| Event log | 2 KB |
| Filter history | 1 KB |
| Free heap | ~250 KB |

## Design Decisions

### Why Single .ino File?

- Simplifies compilation for beginners
- No build system configuration needed
- Works with Arduino IDE directly
- HTML embedded as PROGMEM strings

### Why NVS Over SPIFFS?

- Key-value storage is simpler for configuration
- More reliable (wear-leveling built-in)
- Survives firmware updates
- No filesystem overhead

### Why PubSubClient Over AsyncMqttClient?

- Simpler, synchronous API
- Better compatibility
- Sufficient for this use case
- Well-documented and maintained

## Extending the System

### Adding a New Endpoint

1. Add handler function:
```cpp
void handleNewEndpoint() {
  // Your code here
  server.send(200, "application/json", "{\"status\":\"ok\"}");
}
```

2. Register route in `setupWebServer()`:
```cpp
server.on("/new-endpoint", HTTP_GET, handleNewEndpoint);
```

### Adding a New Setting

1. Add NVS key and variable
2. Add to `loadConfig()` and `saveConfig()`
3. Add to `/config` GET response
4. Add to `/config` POST handler
5. Add HTML input in settings page

### Adding a New MQTT Entity

1. Add discovery message in `publishMqttDiscovery()`
2. Add state topic publishing
3. Add command subscription if needed

## Next Steps

- [[How Motion Detection Works]] - Sensor technology details
- [[Adaptive Filter Design]] - Filter algorithm deep dive
- [[API Reference]] - Complete API documentation
