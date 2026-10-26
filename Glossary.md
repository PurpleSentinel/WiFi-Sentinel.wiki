[Home](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Home) › [Technical reference](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Technical-Reference) › Glossary

# Glossary

| Term | Meaning in WiFi Sentinel |
|---|---|
| Sensor | ESP device observing RF and reporting over USB |
| Collector | Python process validating events, applying rules and storing SQLite evidence |
| SSID | Wi-Fi network name, at most 32 raw bytes |
| BSSID | Wi-Fi basic-service-set address; context rather than authenticated ownership |
| AP / Client / Mixed / Unknown | Evidence-based observed Wi-Fi roles in the recent 24-hour window |
| BLE advertiser | Address/type observed in a BLE advertising report; not necessarily a persistent physical device |
| Public / random address | BLE address types supplied by the radio report, distinct from Wi-Fi identity |
| RSSI | Received signal-strength indication; placement/antenna affect it, not a reliable distance measurement |
| Manufacturer/company ID | Bluetooth advertising-data namespace identifier, distinct from a MAC-prefix registration |
| AD data | BLE advertisement structures containing names, UUIDs and manufacturer/service fields |
| NVS | On-sensor nonvolatile storage for effective sensor settings |
| PMF / Protected bit | Wi-Fi management protection indication; this observer does not verify cryptographic integrity |
| WIDS v1 | USB event/command protocol version, distinct from product release v1.3.0 |
| Retention | Time-based removal of stored evidence; BLE also has per-table record caps |
| Cooldown | Minimum interval before another matching observation may alert within retained cache state |
| Sample factor N | First Wi-Fi advertisement reports immediately, then one per N further observations per identity/type |
| Queue drop | Report not retained for USB export; does not measure every missed RF packet |
| LE 1M legacy | BLE advertising mode collected by this implementation; extended/coded/2M and scan responses are excluded |

Previous: [Roadmap](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Roadmap) · Section: [Technical reference](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Technical-Reference)
