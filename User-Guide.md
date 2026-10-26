[Home](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Home) › User guide

# User guide

Use this section to understand what you are seeing and how to investigate it.
Overview summarizes Wi-Fi activity and shared alerts. Reporting and Devices are
Wi-Fi views; BLE has its own tab to the right of Devices. Configuration, System and
Status are available from every tab. Counts are filtered observations, not exact
inventories or proof of an attack.

## Subpages

- [Dashboard and navigation](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Dashboard)
- [Wi-Fi monitoring](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Wi-Fi-Monitoring)
- [Bluetooth Low Energy monitoring](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/BLE-Monitoring)
- [BLE explorer and readable labels](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/BLE-Explorer)
- [Approximate BLE distance curve](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/BLE-RSSI-Ranging)
- [Alerts and detection](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Alerts-and-Detection)
- [Addresses and vendor details](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/MAC-and-Vendor-Details)
- [Frequently asked questions](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/FAQ)

## Related sections

[Getting started](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Getting-Started) · [Configuration](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Configuration) · [Operations](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Operations) · [Technical reference](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Technical-Reference) · [Development](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Development)

## System health and storage

The **System** toolbar button between Configuration and Status shows host resources, collector uptime and read-only capture/vendor database metrics. Reads are unauthenticated, SQL snapshots are cached for 15 seconds, and Pause stops automatic refreshes. See [System health, API, metric definitions and limits](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/System).

## Retention-age purge

**System → Purge** opens a separate one-time deletion workflow. It previews selected categories and UTC cutoffs, requires the configuration key and typed confirmation, and reports batch progress. Preview is read-only; deletion is permanent. See [Data purge: controls, API, backup and recovery](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Data-Purge).
