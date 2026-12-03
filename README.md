# Attic-Sensors-01

My first IoT project: an ESP8266-01 that reports whether the attic light was left on, plus the attic temperature and humidity from a DHT11, over MQTT.

> **Status:** retired. In January 2024 the attic sensor was moved to ESPHome on a Wemos D1 Mini. This repo keeps the original Arduino sketch and schematic for reference.

![Attic Sensor schematic](Attic%20Sensors.jpg)

## Hardware

- ESP8266-01 module
- DHT11 temperature/humidity sensor, data on **GPIO0** with a 10K pull-up
- Photoresistor light-sensor module (comparator board), digital output to **GPIO2**
- 2N3904 transistor, 100K resistor and 10µF capacitor (C1) to delay the light sensor at power-up (see below)
- 10K pull-up and 0.01µF capacitor (C2) on RST
- 3.3V regulator module, powered from 6–12V

### Why the 2N3904?

The ESP8266-01 won't boot into normal mode unless GPIO2 is high at power-up, but the light sensor pulls GPIO2 low when the light is on. The 2N3904 switches the light sensor's ground, and R1/C1 hold its base low long enough for the ESP to start before the sensor can pull GPIO2 low.

## What it does

Every 30 seconds it publishes to the MQTT broker at `192.168.1.124`:

| Topic | Value |
|---|---|
| `attic/light_status` | `on` or `off` |
| `attic/temperature` | Temperature, °F |
| `attic/humidity` | Relative humidity, % |
| `attic/heatindex` | Heat index, °F |

The node uses a static IP of `192.168.1.143` and connects to MQTT as client ID `ESP8266Attic`.

## Building

1. In the Arduino IDE, install the ESP8266 board package and these libraries from Library Manager:
   - **DHT sensor library** by Adafruit (plus its dependency, **Adafruit Unified Sensor**)
   - **PubSubClient** by Nick O'Leary
2. Copy `attic/secrets.example.h` to `attic/secrets.h` and fill in your WiFi SSID and password. `secrets.h` is in `.gitignore`, so it never gets committed.
3. Open `attic/attic.ino`, select **Generic ESP8266 Module**, and upload.

## Files

- `attic/attic.ino` — the Arduino sketch
- `attic/secrets.example.h` — template for your WiFi credentials
- `Attic Sensors.jpg` / `Attic Sensor.psd` — wiring diagram (9/5/2017)
- `Attic Sensors.txt` — original build notes

## License

No license. All rights reserved.
