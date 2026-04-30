# Smart Gas Safety Monitor

An ESP32-based IoT safety system combining **AI person detection** with **gas leak monitoring** to automate emergency responses and deliver instant Telegram alerts. The system runs across two devices: a PC running YOLO11s inference and an ESP32 running MicroPython to control all physical components.

---

## 📋 Table of Contents

- Architecture
- Hardware Components
- Pin Configuration
- System Logic
- Telegram Bot
- LED & Display Indicators
- Getting Started
- Dependencies
- Project Structure

---

## Architecture

```
┌─────────────────────────────┐         ┌──────────────────────────────────┐
│        PC / Server          │         │     ESP32 (MicroPython)          │
│                             │         │                                  │
│  ESP32-CAM MJPEG stream ──► │         │  MQ5 ──► ADC                     │
│  YOLO11s inference          │  MQTT   │  DHT11 ──► Temp / Humidity       │
│  person detection ──────────┼────────►│  Relay, Buzzer, NeoPixel, LCD    │
│  publishes: detected, count │         │  Telegram alerts                 │
└─────────────────────────────┘         └──────────────────────────────────┘
```

The PC connects to the **ESP32-CAM's MJPEG stream** (port 81), runs YOLO11s inference, and publishes detection results to an **MQTT broker**. The ESP32 subscribes to that topic and combines person detection state with live sensor readings to drive all outputs.

---

## Hardware Components

| Component | Role |
|---|---|
| **ESP32-CAM** | Streams video; YOLO11s runs on the PC using this feed |
| **ESP32** | Main controller running MicroPython |
| **MQ5 Gas Sensor** | Detects LPG and combustible gases (ADC raw, threshold: 2000) |
| **DHT11** | Temperature and humidity sensing |
| **Relay Module** | Auto shutoff or ventilation control |
| **Active Buzzer** | Audible alarm during gas alert |
| **NeoPixel LED Strip** | 27-LED RGB status indicator |
| **I2C LCD Display** | 16×2 local readout (addr `0x27`) |

---

## Pin Configuration

| Component | GPIO Pin |
|---|---|
| DHT11 | 33 |
| MQ5 Gas Sensor | 35 (ADC, 12-bit, 11dB attn) |
| Buzzer | 12 |
| Relay | 15 |
| NeoPixel Data | 23 |
| LCD SDA | 21 |
| LCD SCL | 22 |

---

## System Logic

### 🚨 Gas HIGH + Person Detected (`gas_raw ≥ 2000`)
- Relay → **OFF** *(requires manual intervention)*
- NeoPixel → **flashing RED**
- Buzzer → **ON**
- Telegram alert sent every **5 seconds**:
  > *"Person detected — please check immediately! Relay: OFF"*

### 🚨 Gas HIGH + No Person Detected (`gas_raw ≥ 2000`)
- Relay → **ON** *(auto shutoff / ventilation activated)*
- NeoPixel → **flashing RED**
- Buzzer → **ON**
- Telegram alert sent every **5 seconds**:
  > *"No person detected! Relay: ON — Gas tap auto shutoff activated!"*

### ✅ Gas Level Normal (`gas_raw < 2000`)
- Relay → **OFF**
- Buzzer → **OFF**
- NeoPixel → **steady GREEN**
- If recovering from a previous alert → one-time Telegram recovery message sent

### 🔄 On Boot
- Reads DHT11 and MQ5 once, sends full status to Telegram
- Skips Telegram backlog (no spam from old messages)
- LCD shows `System Ready`, buzzer beeps twice

### Gas Level Labels

| Raw ADC Value | Label |
|---|---|
| < 1000 | Clean |
| 1000 – 1999 | Low |
| 2000 – 2999 | Mid |
| ≥ 3000 | HIGH |

---

## Telegram Bot

| Event | Message Sent |
|---|---|
| Boot | Full system status + sensor readings |
| Gas alert (person present) | Alert + relay OFF notice, every 5s |
| Gas alert (no person) | Alert + relay ON / auto shutoff, every 5s |
| Gas recovered | One-time recovery confirmation |
| `/status` command | Live temp, humidity, gas level, person state, relay state |

Telegram is polled every **2 seconds** for incoming commands.

---

## LED & Display Indicators

| NeoPixel | Meaning |
|---|---|
| 🟢 Steady Green | Normal — gas clear |
| 🔴 Flashing Red | Gas alert active |

**LCD Display (16×2)**

| Condition | Row 1 | Row 2 |
|---|---|---|
| Normal | `T:25C H:65%` | `Gas:850 Clean` |
| Alert + person | `!! GAS ALERT !!` | `Person Present` |
| Alert + no person | `!! GAS ALERT !!` | `AUTO SHUTOFF ON` |

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/your-username/smart-gas-safety-monitor.git
cd smart-gas-safety-monitor
```

### 2. Configure credentials

In `main.py`, update:

```python
ssid     = "your_wifi_ssid"
password = "your_wifi_password"

BOT_TOKEN = "your_telegram_bot_token"
CHAT_ID   = "your_telegram_chat_id"

MQTT_BROKER = "your_pc_local_ip"   # e.g. 10.30.0.x
```

In `camera.py`, update:

```python
ESP32_IP    = "your_esp32cam_ip"   # e.g. 10.30.0.199
MQTT_BROKER = "localhost"          # or your broker IP
```

### 3. Download the YOLO11s model

This project uses the pre-trained **YOLO11s** person detection model by [Luis Martins on Kaggle](https://www.kaggle.com/models/luiscrmartins/yolo11s-trained-to-detect-person).

Download and place the weights at:

```
1/best.pt
```

### 4. Flash the ESP32 with MicroPython

Install [Thonny](https://thonny.org/) or use `mpremote` / `ampy` to upload `main.py` to your ESP32.

### 5. Set up the MQTT broker

Install Mosquitto (or use any MQTT broker) on your PC:

```bash
# macOS
brew install mosquitto && brew services start mosquitto

# Ubuntu / Debian
sudo apt install mosquitto mosquitto-clients
sudo systemctl enable --now mosquitto
```

### 6. Run the camera detection script

```bash
pip install ultralytics opencv-python paho-mqtt numpy
python camera.py
```

The detection window will open showing the live annotated feed. Press `q` to quit.

> If the MJPEG stream at port 81 is unavailable, `camera.py` automatically falls back to polling `/capture`.

---

## Dependencies

**ESP32 (MicroPython)**
- `umqtt.simple` — MQTT client
- `urequests` — Telegram HTTP calls
- `neopixel` — NeoPixel control
- `dht` — DHT11 sensor
- Built-in: `machine`, `network`, `json`, `gc`

**PC / Camera Script (Python 3)**
- [Ultralytics YOLO11](https://github.com/ultralytics/ultralytics)
- [YOLO11s Person Detection Model](https://www.kaggle.com/models/luiscrmartins/yolo11s-trained-to-detect-person) by Luis Martins
- `opencv-python`
- `paho-mqtt`
- `numpy`

---

## Project Structure

```
smart-gas-safety-monitor/
├── main.py          # MicroPython firmware — sensors, relay, LCD, Telegram, MQTT sub
├── camera.py        # PC script — ESP32-CAM stream, YOLO11s inference, MQTT pub
├── 1/
│   └── best.pt      # YOLO11s pretrained weights (download from Kaggle)
└── README.md
```

---

## ⚠️ Safety Notice

This project is a **prototype** and should not replace certified gas detectors. Always follow local safety codes and install approved gas detection equipment in any occupied building.

---

## License

MIT License — free to use, modify, and distribute with attribution.
