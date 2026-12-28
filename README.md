# IoTLab: ESP32 Temperature & Humidity Monitor

Two ESP32 nodes measure temperature and humidity and show them on a live web dashboard.

**Live dashboard:** https://shaeemimran75.github.io/IoTLab-Project/

## How it works

```
Node 1 (ESP32 + DHT) --+-- MQTT (HiveMQ), every 2 s ----+--> Dashboard (GitHub Pages)
Node 2 (ESP32 + DHT) --+-- HTTPS (ThingSpeak), every 20 s --+
```

MQTT carries the live readings. ThingSpeak stores the history.

## Nodes

| Node | Data pin | ThingSpeak channel | Setting |
| --- | --- | --- | --- |
| Node 1 | GPIO32 | 3629907 | `NODE_ID 1` |
| Node 2 | GPIO23 | 3629908 | `NODE_ID 2` |

Wiring: VCC to 3V3, DATA to the pin above, GND to GND.

Each ThingSpeak channel uses Field 1 = Temperature, Field 2 = Humidity, Field 3 = Heat Index, and must be shared publicly.

## Option A: Wokwi simulation (DHT22)

- [Node 1 project](https://wokwi.com/projects/484582127727059969)
- [Node 2 project](https://wokwi.com/projects/484582112190304257)

1. Open a project and replace the placeholder `WRITE_KEY` for that node with its ThingSpeak Write API key.
2. Start the simulation.
3. Check the serial monitor for `MQTT reading published!` and `ThingSpeak saved entry #`.

## Option B: Physical boards (DHT21 / AM2301)

1. In Arduino IDE, install the `esp32` board package and the libraries `DHT sensor library` (Adafruit), `Adafruit Unified Sensor` and `PubSubClient`.
2. Put `esp32_dht21.ino` in a folder named `esp32_dht21`.
3. Copy `secrets.example.h` into that folder as `secrets.h`, then add your Wi-Fi details and Write API keys.
4. Set `NODE_ID`, select **ESP32 Dev Module** and upload.
5. Open the Serial Monitor at 115200 baud.

Add a 10 kΩ pull-up between DATA and 3V3 if your sensor module has none.

## Dashboard

The dashboard is `index.html`, hosted with GitHub Pages from the `main` branch. Add `?demo` to the URL to preview it with simulated data.

## Security notes

- Never commit real Write API keys or Wi-Fi passwords.
- The HiveMQ broker is public, so anyone who knows the topic can read or publish to it.
- TLS certificate checking is disabled in the firmware.


| Rafia Ameen | 20231-34972 |

Submitted to **Dr. Ali Akbar Siddiqui**, Department of Computer Science, Institute of Business Management (IoBM).
