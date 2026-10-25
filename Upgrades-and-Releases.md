[Home](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Home) › [Operations](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Operations) › Upgrades and releases

# Upgrades and releases

## Release history

| Release | Main additions |
|---|---|
| [1.2 / v1.2.0](https://github.com/PurpleSentinel/WiFi-Sentinel/releases/tag/v1.2.0) | Passive BLE, dedicated BLE tab, runtime controls, optional matches and bounded BLE storage |
| [1.1 / v1.1.0](https://github.com/PurpleSentinel/WiFi-Sentinel/releases/tag/v1.1.0) | Idle retention, lossless SSIDs, recurring protected-SSID alerts and per-AP sampling |
| [1.0 / v1.0.0](https://github.com/PurpleSentinel/WiFi-Sentinel/releases/tag/v1.0.0) | Initial released Wi-Fi monitoring/dashboard feature set |

GitHub releases provide source archives. Release 1.2 does not attach a compiled
firmware binary; build for the verified target. Publishing a release does not
restart a collector or reflash installed hardware.

## Before upgrading

Record the installed version, sensor/USB identity, Wi-Fi band/channel, sampling,
BLE state/timing and effective collector policy. Back up the SQLite database using
its backup API or while the collector is stopped. Preserve the environment,
saved settings and write key privately. Old alerts may lack source identities
and old SSIDs may lack raw bytes; upgrades do not invent missing evidence.

## Upgrade order

1. Read release notes and [Validation](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Validation).
2. Stop the collector and update/install its Python package first.
3. Build firmware with ESP-IDF 5.5.4 and the verified C6 target.
4. Flash the complete image set: bootloader, enlarged app partition table and
   application. Preserve NVS; do not flash the unrelated USB device.
5. Restart the collector, check health/serial state and fresh Wi-Fi observations.
6. Confirm saved BLE state or enable it deliberately; inspect Status and BLE.
7. Confirm channel, sampling, retention and alerts still match your intent.

The BLE large single-app layout keeps NVS at 0x9000 and app at 0x10000. Do not
assume an app-only flash will fit an older layout. No authenticated OTA workflow
or universal downgrade migration is supplied. Test restoration/downgrade against
backups and matching firmware/protocol/schema before relying on it.

## After upgrading

Watch report drops, resource use, log errors and database growth. Compare
observations over representative traffic periods. Shared-radio measurements
cannot establish comprehensive capture without an independent RF reference.
See [Runbook](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Operations-Runbook) and [Firmware](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Firmware).

Previous: [Health, retention and troubleshooting](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Operations-Runbook) · Section: [Operations](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Operations) · Next: [Security and privacy](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Security-and-Privacy)
