# Security Model

Understanding the security architecture helps you deploy the sensor safely in your environment.

## Security Overview

```
┌──────────────────────────────────────────────────────────────────┐
│                         Network Boundary                          │
│                                                                    │
│   ┌─────────────────────────────────────────────────────────┐    │
│   │                    ESP32 Motion Sensor                    │    │
│   │                                                           │    │
│   │   ┌─────────────────┐    ┌────────────────────────────┐ │    │
│   │   │  Web Interface   │    │       REST API             │ │    │
│   │   │                  │    │                            │ │    │
│   │   │  ┌────────────┐ │    │  ┌───────────────────────┐│ │    │
│   │   │  │ Public     │ │    │  │ Public Endpoints     ││ │    │
│   │   │  │ Pages      │ │    │  │ /status, /diagnostics││ │    │
│   │   │  └────────────┘ │    │  └───────────────────────┘│ │    │
│   │   │                  │    │                            │ │    │
│   │   │  ┌────────────┐ │    │  ┌───────────────────────┐│ │    │
│   │   │  │ Protected  │ │    │  │ Protected Endpoints  ││ │    │
│   │   │  │ Settings   │ │    │  │ /config POST         ││ │    │
│   │   │  │ (Session)  │ │    │  │ (API Key)            ││ │    │
│   │   │  └────────────┘ │    │  └───────────────────────┘│ │    │
│   │   └─────────────────┘    └────────────────────────────┘ │    │
│   │                                                           │    │
│   │   ┌─────────────────────────────────────────────────┐   │    │
│   │   │                  MQTT Client                      │   │    │
│   │   │  - Username/Password Authentication              │   │    │
│   │   │  - Optional TLS Encryption                       │   │    │
│   │   └─────────────────────────────────────────────────┘   │    │
│   │                                                           │    │
│   │   ┌─────────────────────────────────────────────────┐   │    │
│   │   │                Configuration (NVS)                │   │    │
│   │   │  - Passwords stored as SHA-256 hashes            │   │    │
│   │   │  - API keys stored securely                       │   │    │
│   │   └─────────────────────────────────────────────────┘   │    │
│   │                                                           │    │
│   └───────────────────────────────────────────────────────────┘    │
│                                                                    │
└──────────────────────────────────────────────────────────────────┘
```

## Authentication Methods

### Web Password (Session-Based)

Protects the Settings page in the web interface.

**How it works:**
1. User enters password on login form
2. Server hashes input with SHA-256
3. Compares with stored hash
4. If match, sets session cookie
5. Cookie validates future requests

**Storage:** Password stored as SHA-256 hash in NVS (never plaintext)

**Session:** Cookie-based, expires on browser close

### API Key

Protects REST API endpoints that modify configuration.

**How it works:**
1. Client includes `X-API-Key` header
2. Server compares with stored key
3. If match, request proceeds

**Generation:** 32-character random alphanumeric string

**Storage:** Stored in NVS (hashed)

### MQTT Credentials

For connecting to MQTT brokers.

**Storage:** Username stored plaintext, password stored encrypted in NVS

**Note:** MQTT credentials protect the connection to the broker, not access from the broker to the sensor.

## Endpoint Security

### Public Endpoints (No Authentication)

| Endpoint | Reason |
|----------|--------|
| `GET /` | Dashboard needs to load |
| `GET /status` | Allows web UI to poll |
| `GET /diagnostics` | Read-only diagnostic info |
| `GET /diag` | Diagnostics page |
| `GET /api` | API documentation |
| `GET /about` | About page |

### Protected Endpoints (Authentication Required)

| Endpoint | Auth Method | Action |
|----------|-------------|--------|
| `GET /config` | API Key | Read configuration |
| `POST /config` | API Key | Modify settings |
| `POST /reset-counters` | API Key | Reset statistics |
| `POST /factory-reset` | API Key | Wipe all settings |
| `POST /reboot` | API Key | Reboot device |
| Settings page | Session | Modify via web UI |

## Threat Model

### Assumed Threats

| Threat | Mitigation |
|--------|------------|
| Unauthorized config changes | API key / password required |
| Password sniffing | Hashed storage, no plaintext transmission |
| Brute force attacks | Rate limiting on failed auth |
| Session hijacking | Session expires on browser close |
| MQTT interception | Optional TLS support |

### Out of Scope

| Threat | Reason |
|--------|--------|
| Physical device access | Attacker can flash new firmware |
| Network sniffing (HTTP) | Use HTTPS proxy if needed |
| Denial of service | Not mitigated, embedded device |
| Firmware tampering | No secure boot implemented |

## Rate Limiting

To prevent brute force attacks:

- **Failed authentication:** After 5 consecutive failures, 60-second cooldown
- **API requests:** 10 requests/minute for authenticated endpoints
- **Status polling:** No limit (needed for real-time UI)

## Security Recommendations

### Network Security

1. **Isolate on IoT VLAN:** Don't put sensor on main network
2. **Firewall rules:** Only allow necessary traffic
3. **No internet exposure:** Don't port-forward to sensor

### Credential Management

1. **Use strong passwords:** 12+ characters, mixed case, numbers
2. **Unique credentials:** Don't reuse passwords
3. **Rotate API keys:** Generate new keys periodically

### MQTT Security

1. **Use authentication:** Always set MQTT username/password
2. **Enable TLS:** Use port 8883 with encryption
3. **Limit broker access:** Firewall MQTT broker

### Physical Security

1. **Secure mounting:** Prevent easy physical access
2. **Hidden placement:** Don't advertise sensor location
3. **Tamper awareness:** Check device regularly

## Limitations

### No HTTPS

The ESP32 serves HTTP, not HTTPS:
- TLS is CPU-intensive for ESP32
- Self-signed certs cause browser warnings
- Most use is on local network

**Mitigation:** Use a reverse proxy (nginx) for HTTPS if needed.

### Passwords in URLs

Some services require credentials in webhook URLs:
- These may appear in logs
- Use token-based auth when possible

### NVS Security

ESP32 NVS is not encrypted by default:
- Physical access allows reading flash
- Passwords are hashed but not invulnerable

**Mitigation:** Restrict physical access to device.

## Factory Reset

To clear all credentials and settings:

1. **Web interface:** Settings → Factory Reset
2. **API:** `POST /factory-reset` with API key
3. **Hard reset:** Erase flash via USB:
   ```bash
   esptool.py --port /dev/ttyUSB0 erase_flash
   ```

After factory reset:
- All settings return to defaults
- WiFi credentials must be re-entered
- Passwords and API keys are cleared

## Audit Log

The event log (visible in Diagnostics) records:
- Boot events
- WiFi connection/disconnection
- MQTT connection/disconnection
- Alarm events

It does NOT record:
- Authentication attempts
- Configuration changes
- API access

## Next Steps

- [[Configuration Reference]] - Security settings details
- [[API Reference]] - Authentication headers
- [[Architecture Overview]] - System design
