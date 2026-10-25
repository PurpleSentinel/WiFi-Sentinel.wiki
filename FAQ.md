[Home](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Home) › [User guide](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/User-Guide) › Frequently asked questions

# Frequently asked questions

## Does the Pi need to join the monitored Wi-Fi?

No. Sensor observations arrive over USB. The Pi may use Ethernet for the
collector/dashboard without changing its own Wi-Fi configuration.

## Is Raspberry Pi 4 sufficient?

It is the tested collector for this installation. Use a stable supply and
storage, watch drop counters/database size and avoid extrapolating this prototype
to large multi-sensor workloads without measurement.

## Can another USB ESP remain connected?

Yes, if the correct sensor by-ID port is selected and power is adequate. Leave
the unrelated device's port to its application. Do not identify the sensor by a
possibly changing tty number alone.

## Why is a known SSID missing?

Check band/channel, sampling, RF placement and receive health. The current C6
cannot monitor 5 GHz or 6 GHz; it hears one 2.4 GHz Wi-Fi channel at a time.

## Is the dashboard live?

With an enabled serial input and fresh sensor timestamps, it shows stored live
observations on a five-second refresh. Demo/replay data is synthetic/historical.
Only the active tab polls its data. Pause freezes display, not collection.

## Where did the BLE data go?

It is in **BLE**, immediately after Devices. Reporting and Devices show Wi-Fi.
Shared BLE alerts remain in Alerts; scan controls and health are in Configuration
and Status.

## Why is a BLE device unnamed, absent or duplicated?

Passive scanning excludes scan responses and extended advertisements, so some
names/devices are unavailable. Filters, deduplication, RF competition, placement
and limits also affect visibility. Private address rotation creates new
advertiser identities; row counts are not exact physical-device counts.

## Does a red MAC prove an attacker or vendor ownership?

No. Red means the address was recorded as an alert source. Addresses and names
can be spoofed. Vendor registration is an organization allocation; Bluetooth
company IDs describe an advertising-data namespace. Random BLE addresses never
trigger prefix-based lookup from their dialog.

## Why do saved values override my environment?

Collector editable policy is loaded from `.settings.json` beside its database;
sensor NVS overrides compiled firmware defaults. They are separate persistence
layers. See [Settings reference](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Configuration-Reference).

## Can Wi-Fi and BLE coverage be guaranteed simultaneously?

No. They share the C6 radio and the sniffer/scan combination has unstable
performance. Use independent sensors/collectors when coverage continuity matters.
Queue drops do not account for all RF/driver loss.

## Does it detect password guessing or jam/disconnect devices?

No password verification, jamming, disconnection, injection or automatic
containment is implemented. Wi-Fi management-status heuristics are not WPA/SAE
password outcomes. See [Detection](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Alerts-and-Detection).

Previous: [Addresses and vendor details](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/MAC-and-Vendor-Details) · Section: [User guide](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/User-Guide)
