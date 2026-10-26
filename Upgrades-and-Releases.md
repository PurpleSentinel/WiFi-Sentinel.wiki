[Home](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Home) › [Operations](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Operations) › Upgrades and releases

# Upgrades and releases

## Release history

| Release | Main additions |
|---|---|
| [1.3.1 / v1.3.1](https://github.com/PurpleSentinel/WiFi-Sentinel/releases/tag/v1.3.1) | Experimental security scope notice and collector version metadata |
| [1.3 / v1.3.0](https://github.com/PurpleSentinel/WiFi-Sentinel/releases/tag/v1.3.0) | BLE explorer/curve, dashboard layout, System, Purge and automatic retention |
| [1.2 / v1.2.0](https://github.com/PurpleSentinel/WiFi-Sentinel/releases/tag/v1.2.0) | Passive BLE, dedicated BLE tab, runtime controls, optional matches and bounded BLE storage |
| [1.1 / v1.1.0](https://github.com/PurpleSentinel/WiFi-Sentinel/releases/tag/v1.1.0) | Idle retention, lossless SSIDs, recurring protected-SSID alerts and per-AP sampling |
| [1.0 / v1.0.0](https://github.com/PurpleSentinel/WiFi-Sentinel/releases/tag/v1.0.0) | Initial released Wi-Fi monitoring/dashboard feature set |

GitHub releases provide source archives. Release 1.3.1 does not attach a compiled
firmware binary; its C6 firmware source is unchanged from v1.2.0. Publishing
a release does not restart a collector or reflash installed hardware. See
[Release 1.3.1 notes](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Release-1.3.1) and
[Release 1.3 notes](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Release-1.3).

## Before upgrading

Record the installed version, sensor/USB identity, Wi-Fi band/channel, sampling,
BLE state/timing and effective collector policy. Back up the SQLite database using
its backup API or while the collector is stopped. Preserve the environment,
saved settings and write key privately. Old alerts may lack source identities
and old SSIDs may lack raw bytes; upgrades do not invent missing evidence.

## Upgrade order

For v1.2.0 → v1.3.0, back up the database and local settings/key, stop the
collector, update the Python collector/dashboard, then restart it. No firmware
flash is needed. On startup, the existing automatic retention policy can delete
already expired rows. Check **Configuration → Retention** and **System** after
restart. Read the [Release 1.3 notes](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Release-1.3) for exact steps.

Earlier upgrades that introduce BLE firmware need the complete ESP-IDF image set
and verified C6 target; preserve NVS and avoid the unrelated USB device. The BLE
single-app layout keeps NVS at 0x9000 and app at 0x10000. No authenticated OTA or
universal downgrade migration is supplied. Test restoration against backups.

## After upgrading

Watch report drops, resource use, log errors and database growth. Compare
observations over representative traffic periods. Shared-radio measurements
cannot establish comprehensive capture without an independent RF reference.
See [Runbook](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Operations-Runbook) and [Firmware](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Firmware).

Previous: [Health, retention and troubleshooting](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Operations-Runbook) · Section: [Operations](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Operations) · Next: [Security and privacy](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Security-and-Privacy)
