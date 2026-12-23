# 🌱 PlantyOfControl

**A smart plant care system: an ESP32 watches your plant, a Node.js backend records everything, and a live web dashboard lets you check on it and water it from your browser.**

![ESP32](https://img.shields.io/badge/ESP32-Arduino-E7352C?logo=espressif&logoColor=white)
![PlatformIO](https://img.shields.io/badge/PlatformIO-firmware-F5822A?logo=platformio&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-Mosquitto-660066?logo=mqtt&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-TypeScript-339933?logo=node.js&logoColor=white)
![React](https://img.shields.io/badge/React-Vite-61DAFB?logo=react&logoColor=black)
![SQLite](https://img.shields.io/badge/SQLite-storage-003B57?logo=sqlite&logoColor=white)

![PlantyOfControl dashboard](docs/images/dashboard.png)
<sub>The dashboard, shown here with sample data.</sub>

---

## What is it?

PlantyOfControl keeps a plant healthy with as little help from you as possible.

1. **It senses.** An ESP32 board next to the plant measures air temperature and humidity, soil moisture, light, and how much water is left in the tank. It can also report its GPS location.
2. **It reports.** Every 5 seconds the board sends these readings over Wi-Fi to an MQTT broker.
3. **It remembers.** A backend server stores every reading in a database and passes it straight on to the dashboard.
4. **It shows.** The dashboard in your browser shows the live values, a history chart, and a score for how well the conditions suit a plant.
5. **It acts.** The board switches a **water pump** and a **fan** through a relay. In **auto mode** it does this by itself (it waters dry soil and runs the fan when the air is too humid). In **manual mode** you press the buttons on the dashboard.

## Features

- 📡 **Live monitoring**: temperature, humidity, soil moisture, light, water-tank level and GPS
- 📈 **History chart** of soil moisture, humidity and temperature
- 🤖 **Auto mode**: waters the plant when soil moisture drops below 15% and runs the fan when humidity goes above 80%
- 🕹️ **Manual control**: water, fan, switch modes, or stop everything from the dashboard
- 🌿 **Environmental compatibility score**: how well the current conditions match a set of plant profiles
- 🛡️ **Safety built into the firmware**: pump runs are time-limited, there is a cooldown between runs, and actuators switch off when the connection drops (details [below](#safety-rules))
- ⚡ **Realtime updates** over WebSocket, with polling as a fallback, and an offline warning when the device stops reporting
- 🧪 **Runs without hardware** in the [Wokwi](https://wokwi.com) ESP32 simulator

## How it works

```mermaid
flowchart LR
    subgraph Plant["🪴 At the plant"]
        S["Sensors<br/>DHT22 · soil · light<br/>HC-SR04 · GPS"] --> E["ESP32<br/>firmware"]
        E --> R["Relay<br/>💧 pump · 🌀 fan"]
    end

    E -- "telemetry + state<br/>(every 5 s)" --> M[("MQTT broker<br/>Mosquitto")]
    M -- "commands" --> E

    M <--> B["Backend<br/>Node.js + Express"]
    B --> D[("SQLite")]
    B -- "REST API + WebSocket" --> UI["Dashboard<br/>React + Vite"]
    UI -- "pump / fan / mode" --> B
```

| Part | Folder | What it does |
|------|--------|--------------|
| **Firmware** | [`src/`](src), [`include/`](include) | Reads the sensors, publishes telemetry, runs the pump and fan, and applies auto mode and the safety rules |
| **Backend** | [`backend/`](backend) | Subscribes to MQTT, validates messages with Zod, stores them in SQLite, calculates the compatibility score, and serves a REST API and a WebSocket |
| **Dashboard** | [`dashboard/`](dashboard) | React app with live cards, a history chart and control buttons |
| **Docs** | [`docs/`](docs) | MQTT payload spec, wiring guide, Wokwi test checklist |

## 🔌 Hardware

| Component | Purpose | ESP32 GPIO |
|-----------|---------|-----------|
| ESP32 DevKit | The brain | – |
| DHT22 | Air temperature & humidity | `4` |
| Capacitive soil moisture sensor | Soil moisture (ADC) | `34` |
| TEMT6000 | Light level (ADC) | `32` |
| HC-SR04 ultrasonic sensor | Water level in the tank | TRIG `5`, ECHO `18` |
| NEO-M8N GPS (optional) | Location | RX `16`, TX `17` |
| 2-channel relay module | Switches the pump and the fan | Pump `33`, Fan `26` |
| Small water pump + fan | The actuators | through the relay |

All pins and thresholds live in [`include/planty_config.h`](include/planty_config.h). Wiring notes are in [`docs/actuator-wiring.md`](docs/actuator-wiring.md).

> ⚠️ Never power a pump directly from the ESP32. Let the relay switch the pump's own power supply.

## 🚀 Getting started

### Prerequisites

- [Node.js](https://nodejs.org) 20 or newer
- [Mosquitto](https://mosquitto.org/download/) (or any MQTT broker)
- [PlatformIO](https://platformio.org/install/ide?install=vscode) (the VS Code extension is easiest), for the firmware
- Optional: the [Wokwi VS Code extension](https://docs.wokwi.com/vscode/getting-started), to simulate the ESP32

### 1. Start the MQTT broker

The ESP32 connects over your network, so Mosquitto has to listen on all interfaces. Create a `mosquitto.conf`:

```conf
listener 1883 0.0.0.0
allow_anonymous true
```

```bash
mosquitto -c mosquitto.conf -v
```

### 2. Start the backend

```bash
cd backend
npm install
cp .env.example .env     # defaults work for a local Mosquitto
npm run dev
```

The backend listens on **http://localhost:8080** and creates its SQLite database in `backend/data/`.

### 3. Start the dashboard

```bash
cd dashboard
npm install
npm run dev
```

Open **http://localhost:5173**. Vite forwards `/api` and `/ws` to the backend, so nothing else needs configuring.

### 4. Flash the ESP32

1. Copy the secrets template and fill in your Wi-Fi and the **LAN IP of the computer running Mosquitto** (not `127.0.0.1`):

   ```bash
   cp include/secrets.example.h include/secrets.h
   ```

2. Calibrate the soil sensor in `include/planty_config.h`: set `PLANTY_SOIL_DRY_RAW` to the reading in dry air and `PLANTY_SOIL_WET_RAW` to the reading in wet soil.
3. Build, upload and watch the serial log:

   ```bash
   pio run -t upload
   pio device monitor        # 115200 baud
   ```

When you see `[mqtt] connected` in the log, the dashboard should switch to **Online** within a few seconds.

### No hardware? Use Wokwi

The repo includes a Wokwi setup ([`diagram.json`](diagram.json), [`wokwi.toml`](wokwi.toml)) with an ESP32, a DHT22, and two LEDs that stand in for the pump and fan relays. Build once with `pio run`, then start the simulation from the Wokwi VS Code extension. Use `Wokwi-GUEST` as the Wi-Fi SSID with an empty password, and set the MQTT host to your computer's LAN IP. Follow [`docs/wokwi-mqtt-test.md`](docs/wokwi-mqtt-test.md) for a step-by-step check.

## 🤖 Auto mode, manual mode and safety

### Auto mode (default)

On every telemetry cycle the firmware checks:

| Condition | Action |
|-----------|--------|
| Humidity **> 80%** | Fan on (off again once humidity drops) |
| Soil moisture **< 15%** | Pump on for 10 seconds |

You can change both thresholds in `planty_config.h` (`PLANTY_FAN_HUMIDITY_THRESHOLD`, `PLANTY_PUMP_SOIL_THRESHOLD`).

### Manual mode

Use the dashboard buttons (**Water 10s**, **Fan 5s**, **Stop all**, …) or send a command through the API (see [below](#-api)).

### Safety rules

The firmware protects the plant and the hardware no matter what it is told:

- A pump run must have a duration between **250 ms and 30 s**. There is no "on forever".
- The pump waits a **60-second cooldown** between runs.
- Manual watering is **refused if the soil is already above 20%** moisture, so the plant can't be overwatered by accident.
- **Stop all** switches off the pump and fan immediately.
- If the MQTT connection drops, all actuators are switched **off**.
- For 5 seconds after connecting, pump and fan commands are ignored, so a stale command can't fire on reconnect.
- Each command has a unique `cmdId`. The last one is saved in flash, so repeats are ignored even after a reboot.

## 🌿 Environmental compatibility score

The backend compares each new reading with a list of plant profiles stored in the `plant_profiles` table. Each profile has an ideal range for temperature, humidity, soil moisture and light.

- Each profile starts at **100** points.
- For every value outside its ideal range, the profile loses points according to how far off the value is. Temperature counts double.
- The dashboard shows the **best match**: 🟢 80% or more, 🟠 50–79%, 🔴 below 50%.

The built-in profiles (cactus, fern, tomato, orchid) hold placeholder values. Edit them in [`backend/src/db.ts`](backend/src/db.ts) to match your own plants.

## 📨 MQTT topics

All topics are under `planty/v1/{deviceId}` (the default device is `esp32-001`).

| Topic | Direction | Retained | Content |
|-------|-----------|----------|---------|
| `…/telemetry` | device → backend | no | Sensor readings, every 5 s |
| `…/state` | device → backend | yes | Pump/fan on/off, mode, last command |
| `…/cmd` | backend → device | no | `pump`, `fan`, `setMode`, `stopAll` |
| `…/availability` | device → broker | yes | Online/offline (MQTT last will) |

Example telemetry message:

```json
{
  "deviceId": "esp32-001",
  "ts": 1760000000123,
  "seq": 481,
  "tempC": 23.4,
  "humidityPct": 51.2,
  "soilRaw": 2478,
  "soilPct": 41.0,
  "waterLevelPct": 78.0,
  "lightPct": 62.5,
  "rssi": -62
}
```

The full specification, with every field and command, is in [`docs/mqtt-and-payload-spec.md`](docs/mqtt-and-payload-spec.md).

## 🔗 API

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/health` | Health check |
| `GET` | `/api/devices` | All known devices and when they were last seen |
| `GET` | `/api/devices/:id/latest` | Latest telemetry and actuator state |
| `GET` | `/api/devices/:id/telemetry?limit=300` | Telemetry history (max 5000 rows) |
| `POST` | `/api/devices/:id/commands` | Send a command to the device |
| `WS` | `/ws` | Live `telemetry` and `state` events |

Example: water the plant for 1.5 seconds.

```bash
curl -X POST http://localhost:8080/api/devices/esp32-001/commands \
  -H "Content-Type: application/json" \
  -d '{"cmdId":"cmd_test_1","ts":1730000000000,"type":"pump","on":true,"durationMs":1500}'
```

## ⚙️ Configuration

**Backend** (`backend/.env`):

| Variable | Default | Description |
|----------|---------|-------------|
| `PORT` | `8080` | HTTP / WebSocket port |
| `MQTT_URL` | `mqtt://127.0.0.1:1883` | Broker address |
| `MQTT_USERNAME` / `MQTT_PASSWORD` | empty | Broker login, if your broker needs one |
| `MQTT_BASE_TOPIC` | `planty/v1` | Topic namespace |
| `SQLITE_PATH` | `./data/planty.sqlite` | Database file |

**Firmware** (`include/planty_config.h` and `include/secrets.h`): device ID, pins, soil calibration, relay polarity (`PLANTY_RELAY_ACTIVE_LOW`), auto-mode thresholds, pump limits and telemetry interval.

## 📁 Project structure

```
planty-of-control/
├── src/                    # ESP32 firmware (main loop, sensors, MQTT, actuators)
├── include/                # Firmware config, pin map and secrets template
├── backend/                # Node.js + TypeScript: MQTT → SQLite → REST/WebSocket
│   └── src/
├── dashboard/              # React + Vite web dashboard
│   └── src/
├── docs/                   # MQTT spec, wiring guide, Wokwi checklist, images
├── diagram.json            # Wokwi circuit
├── wokwi.toml              # Wokwi simulator config
└── platformio.ini          # PlatformIO build config and libraries
```

## Known limitations

- The device has no real-time clock or NTP yet, so its `ts` field counts milliseconds since boot. The backend also records when each message arrived.
- The plant profiles are placeholders until they are tuned for real plants.
