[Home](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Home) › [Getting started](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Getting-Started) › Quick start

# Quick start

## 1. Get Release 1.2

Use Python **3.10+**, Git and a virtual environment. This starts a software-only
Wi-Fi demonstration and does not open a sensor port or transmit RF.

```bash
git clone --branch v1.2.0 https://github.com/PurpleSentinel/WiFi-Sentinel.git wifi-sentinel
cd wifi-sentinel/collector
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[dev]'
WIDS_SERIAL_PORT= wifi-sentinel demo
WIDS_SERIAL_PORT= wifi-sentinel serve
```

Open `http://127.0.0.1:8181`. This assumes no saved settings override the defaults
and port 8181 is free. Stop with Ctrl+C. Demo data is synthetic and is written to
`collector/sentinel.sqlite3`; use a separate database when keeping real evidence.

## 2. Explore the interface

The tabs are **Overview, Alerts, Reporting, Devices, BLE**. Try the severity
filter and JSON alert export. Click a Wi-Fi address for local/vendor details.
Configuration requires its private write key to save; Status shows sensor health.
Pause freezes display updates, not background collection.

The `demo` command creates Wi-Fi data only. The
[BLE guide](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/BLE-Monitoring) includes a separate software-only BLE replay
example on port 8182, without generating RF.

## 3. Add a live sensor

1. Identify the supported chip and the correct USB by-ID device; read [Hardware](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Hardware).
2. Set up the collector using [Pi setup](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Raspberry-Pi-Setup) or [Fedora setup](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Fedora-Setup).
3. Build/flash the complete firmware image set using [Firmware](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Firmware).
4. Stop the serial monitor; set `WIDS_SERIAL_PORT` and start the collector.
5. Confirm fresh sensor timestamps and Wi-Fi observations on the selected channel.
6. Optionally enable BLE in Configuration, check Status, and open BLE.

BLE initially defaults off, interval/window 100/20 ms. Saved NVS settings override
compiled defaults and survive reboot. Configure trusted BSSIDs/protected SSIDs and
BLE alert rules deliberately; empty BLE alert rules generate no BLE alerts.

## 4. Choose an access method

Keep loopback binding and use SSH forwarding, or use a trusted management LAN
with appropriate network protection. Do not expose the unauthenticated reader
to the internet. See [LAN access recipes](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Configuration-Recipes) and
[Security and privacy](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Security-and-Privacy).

Section: [Getting started](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Getting-Started) · Next: [Hardware and coverage](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Hardware)
