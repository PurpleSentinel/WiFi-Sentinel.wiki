[Home](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Home) › [Configuration](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Configuration) › Configuration recipes

# Configuration recipes

## Locate the write key

From the repository root with the default database:

```bash
cat collector/sentinel.config-key
```

The key is created beside the database after collector startup. Enter it only
into the Configuration dialog or a protected same-origin API request. Do not
paste it into issues, logs or wiki pages. The dialog clears it on close.

## Protect a known SSID

In collector settings, enter protected SSIDs such as `OfficeSecure` and all
legitimate AP BSSIDs in Trusted BSSIDs. A matching advertisement from a different
BSSID can generate `protected_ssid_untrusted_bssid`. Legitimate mesh/extender
BSSIDs must be included. Ordinary names match case insensitively; `hex:4100ff`
uses exact bytes. Prefix a literal reserved-looking name with `utf8:`.

Monitored BSSIDs limits volume rules; it does not disable protected-SSID checks
outside that list. Save collector settings, which resets detection caches/windows.

## Enable BLE and alert on a service

1. Enable BLE in sensor settings, retaining the initial 100/20 ms interval/window.
2. Apply sensor settings and confirm passive scanning/error 0 in Status.
3. Leave BLE filters empty to retain all admitted advertisements, or set
   `service:180f` to retain matching Battery Service advertisements only.
4. Set BLE alert rules to `service:180f` if those observations should alert.
5. Save collector settings. Open BLE for observations and Alerts for matches.

Name, address, service and company rules are ORed. Filters run before alerts.
The default cooldown is 60 seconds per sensor/rule across advertiser addresses.
A rule match is not inherently malicious. Set `ble_duplicate_seconds` to 0 only
when the extra retained volume is justified; the firmware rate ceiling remains.

## Reduce BLE storage

Shorten BLE retention and lower its maximum-record setting. Time limits and row
caps act independently for observations and BLE alerts. Cap enforcement removes
oldest batches, leaving roughly 90% of the configured cap. Deletion reuses SQLite
pages but does not immediately shrink the file. These limits do not change
Wi-Fi retention. Review the ranges in [Settings reference](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Configuration-Reference).

## Access the dashboard over Ethernet

Safer remote access keeps the default `WIDS_HOST=127.0.0.1` and forwards it:

```bash
ssh -L 8181:127.0.0.1:8181 user@pi-host
```

Then open `http://127.0.0.1:8181` locally. For a trusted isolated management LAN,
set `WIDS_HOST` to the Pi's actual Ethernet IPv4 address in `collector/.env`, keep
`WIDS_PORT=8181`, and restart the collector. Browse `http://<pi-lan-ip>:8181`.
This changes the application's listener only, not Pi wireless settings. A changed
DHCP address can invalidate a specific bind address; use a suitable reservation.
Dashboard reads remain unauthenticated, and a key does not encrypt HTTP. Use an
authenticated TLS gateway or SSH across untrusted links.

## Recover configuration defaults

Collector editable settings are saved in the database's `.settings.json` file
and override environment defaults. Stop the collector and move that file aside
to return to environment policy, then restart. Preserve a backup. Sensor settings
are separate in NVS; use the sensor controls to change them rather than erasing
NVS. A timeout is uncertain: reload effective settings before retrying.

Previous: [Settings and runtime controls](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Configuration-Reference) · Section: [Configuration](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Configuration)
