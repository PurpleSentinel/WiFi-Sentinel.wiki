[Home](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Home)

# WiFi Sentinel product wiki

> **Experimental project:** WiFi Sentinel exists to explore and understand the ESP32-C6 and its Wi-Fi/BLE capabilities. It is not a production-capable security solution and does not conform to expected secure design practices. Do not rely on it as your sole security monitor or expose its dashboard/API to untrusted networks. See [Security and privacy](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Security-and-Privacy) for known limitations.

Welcome to the WiFi-Sentinel wiki!

WiFi Sentinel is a passive wireless observation product built around an
**ESP32-C6 USB sensor** and a **Raspberry Pi 4 or Linux collector**. It observes
Wi-Fi management frames and optional Bluetooth Low Energy advertisements, stores
local evidence and alerts, and provides a browser dashboard.

This wiki documents **Release 1.3.1 / v1.3.1**, including the BLE explorer,
RSSI curve, full-width dashboard, System/Purge and automatic retention. The
collector/dashboard is v1.3.1; unchanged C6 firmware remains v1.2.0. The tested sensor is ESP32-C6 QFN40
revision v0.0, connected by native USB Serial/JTAG to a Raspberry Pi 4 Model B
Rev 1.2. Its exact commercial PCB/antenna remains unidentified. The C6 monitors
2.4 GHz Wi-Fi only; the separate C5/5 GHz code path remains unvalidated.

## Start here

| Your goal | Read first |
|---|---|
| Try the dashboard without hardware | [Quick start](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Quick-Start) |
| Deploy the Pi and USB sensor | [Hardware](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Hardware) → [Pi setup](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Raspberry-Pi-Setup) → [Firmware](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Firmware) |
| Understand the five dashboard tabs | [Dashboard guide](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Dashboard) |
| Enable Bluetooth monitoring | [BLE monitoring](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/BLE-Monitoring) |
| Tune detection or retention | [Configuration](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Configuration) |
| Investigate an alert or missing data | [Detection](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Alerts-and-Detection) and [Runbook](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Operations-Runbook) |

## What the product does

| Area | Functionality and version |
|---|---|
| Wi-Fi | Fixed-channel management-frame metadata, sampled beacons/probe responses, authentication/association and disconnect observations |
| BLE | Optional passive legacy LE 1M advertisements, names, services, manufacturer/service data and raw advertising bytes |
| Alerts | Wi-Fi burst thresholds, protected-SSID/untrusted-BSSID heuristics and optional exact BLE match rules |
| Dashboard | **Overview → Alerts → Reporting → Devices → BLE**, plus Configuration, System and Status dialogs |
| Storage | Local SQLite, configurable automatic retention, independent BLE caps and previewed one-time Purge |
| Device details | Evidence-based Wi-Fi roles, clickable addresses, vendor registration and privacy-aware BLE details |
| Release 1.3 BLE explorer | Readable SIG company/service labels, protected aliases/notes and search/filter/sort controls |
| Release 1.3 RSSI curve | Per-identity model/reference controls, raw/median estimates and explicit approximate/uncalibrated labels |

The sensor reports through **USB**, so it does not need to join the monitored
Wi-Fi network. The Pi can serve the dashboard over Ethernet while the USB sensor
monitors RF. The default web address is `http://127.0.0.1:8181`.

## Important limits

Wi-Fi sniffing and BLE scanning share the C6 radio; simultaneous coverage is best
effort. A single Wi-Fi sensor listens on one channel. The default collector reads
one live USB input. BLE does not collect extended advertisements, Bluetooth
Classic or scan-response data. The product does not inject frames, disconnect
clients, guess passwords or take automated countermeasures.

Addresses, names and alerts are observations, not authenticated identities or
proof of an attack. Dashboard reads are unauthenticated; configuration writes
require a key and same-origin request. Protect access and retain only the data
you need. Read [Security and privacy](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Security-and-Privacy).

## Documentation hierarchy

### [Getting started](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Getting-Started)

- [Quick start](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Quick-Start)
- [Hardware and coverage](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Hardware)
- [Raspberry Pi setup](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Raspberry-Pi-Setup)
- [Fedora development setup](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Fedora-Setup)
- [Build and flash firmware](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Firmware)

### [User guide](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/User-Guide)

- [Dashboard and navigation](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Dashboard)
- [Wi-Fi monitoring](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Wi-Fi-Monitoring)
- [Bluetooth Low Energy monitoring](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/BLE-Monitoring)
- [BLE explorer and readable labels](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/BLE-Explorer)
- [Approximate BLE distance curve](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/BLE-RSSI-Ranging)
- [Alerts and detection](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Alerts-and-Detection)
- [Addresses and vendor details](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/MAC-and-Vendor-Details)
- [Frequently asked questions](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/FAQ)

### [Configuration](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Configuration)

- [Settings and runtime controls](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Configuration-Reference)
- [Configuration recipes](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Configuration-Recipes)

### [Operations](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Operations)

- [Health, retention and troubleshooting](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Operations-Runbook)
- [Upgrades and releases](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Upgrades-and-Releases)
- [Release 1.3.1 notes](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Release-1.3.1)
- [Release 1.3 notes](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Release-1.3)
- [Security and privacy](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Security-and-Privacy)

### [Technical reference](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Technical-Reference)

- [Architecture and data flow](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Architecture)
- [USB protocol and HTTP API](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Protocol-and-API)
- [Validation and known limits](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Validation)
- [Roadmap](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Roadmap)
- [Glossary](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Glossary)

### [Development](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Development)

- [Contributing and testing](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Contributing)
- [Upstream references](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Upstream-References)
- [Vendor data provenance](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Vendor-Data)

## Project links

[Repository](https://github.com/PurpleSentinel/WiFi-Sentinel) · [Release 1.3.1](https://github.com/PurpleSentinel/WiFi-Sentinel/releases/tag/v1.3.1) · [Issues](https://github.com/PurpleSentinel/WiFi-Sentinel/issues)

## System health and storage

The **System** toolbar button between Configuration and Status shows host resources, collector uptime and read-only capture/vendor database metrics. Reads are unauthenticated, SQL snapshots are cached for 15 seconds, and Pause stops automatic refreshes. See [System health, API, metric definitions and limits](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/System).

## Retention-age purge

**System → Purge** opens a separate one-time deletion workflow. It previews selected categories and UTC cutoffs, requires the configuration key and typed confirmation, and reports batch progress. Preview is read-only; deletion is permanent. See [Data purge: controls, API, backup and recovery](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Data-Purge).

## Automatic retention controls

**Configuration → Retention** sets ongoing Wi-Fi/BLE age limits, automatic age deletion, interval and BLE record cap. A read-only preview shows UTC cutoffs before a key-protected save; shorter limits require typed confirmation. See [Automatic retention: policy, status, API and limits](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Automatic-Retention).
