[Home](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Home) › Configuration

# Configuration

There are three configuration layers: sensor settings saved in NVS, editable
collector policy saved beside the database, and connection settings loaded from
the environment at startup. Sensor and collector saves are separate operations.
The complete reference lists fields/ranges; recipes show common workflows.

## Subpages

- [Settings and runtime controls](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Configuration-Reference)
- [Configuration recipes](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Configuration-Recipes)

## Related sections

[Getting started](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Getting-Started) · [User guide](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/User-Guide) · [Operations](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Operations) · [Technical reference](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Technical-Reference) · [Development](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Development)

## Automatic retention controls

**Configuration → Retention** sets ongoing Wi-Fi/BLE age limits, automatic age deletion, interval and BLE record cap. A read-only preview shows UTC cutoffs before a key-protected save; shorter limits require typed confirmation. See [Automatic retention: policy, status, API and limits](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Automatic-Retention).
