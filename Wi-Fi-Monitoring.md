[Home](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Home) › [User guide](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/User-Guide) › Wi-Fi monitoring

# Wi-Fi monitoring

## How observations reach the Pi

The C6 listens to radio traffic and sends WIDS JSON records over USB. The Pi does
not need to join the monitored SSID and does not require that SSID's password.
The Pi's Ethernet link can carry dashboard access independently of RF monitoring.
The application does not reconfigure the Pi's Wi-Fi.

## Coverage and channels

The deployed C6 supports 2.4 GHz only. A missing 5 GHz SSID is expected: changing
software settings cannot add a 5 GHz radio to it. One sensor listens on one
fixed primary channel, subject to its reported country profile. There is no
implemented channel-hopping schedule. C5/5 GHz is a separate unvalidated path.

Change channel with Configuration → sensor settings. Acknowledge the new value,
then check Status and fresh frames. Changing channels changes coverage; it does
not retrospectively recover missed traffic. Use independent sensors/collectors
for channels that require continuous coverage; one collector currently reads
one live USB port.

## Frame types and sampling

Captured management subtypes include beacon, probe response, authentication,
association/reassociation requests and responses, deauthentication and
disassociation. User data and control packets are not captured.

Beacons/probe responses use independent counters per BSSID/channel/subtype:
first sighting is reported, then one per N further observations. Default N is 20;
N=1 reports every advertisement selected by the receive callback. Fixed state
holds 64 BSSID/channel entries, evicting oldest entries under churn. Other
management subtypes are unsampled by this policy. Queue/driver/RF loss remains
possible, so frame counts do not equal all packets sent.

## SSIDs and identities

Firmware preserves up to 32 SSID bytes as `ssid_hex`. Printable UTF-8 displays
normally; invalid/control bytes are escaped. Hidden/unavailable names stay
explicitly unknown. Old sanitized text cannot be reconstructed.

Devices classifies AP, Client/Host, Mixed and Unknown using recent subtype/address
evidence. BSSID presence alone is insufficient. A MAC prefix identifies a
registration, not the owner, model or authenticated sender. Red addresses mark
retained alert sources. Read [Dashboard](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Dashboard) and
[Address details](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/MAC-and-Vendor-Details).

## Practical investigation

Check channel, placement, antenna, timestamps and drops before interpreting a
quiet view. Correlate alarms with AP logs and maintenance windows. Authentication
status is not WPA/SAE password verification, and the Protected bit is not a PMF
integrity check. Enabling BLE competes for the same radio; read
[BLE coverage limits](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/BLE-Monitoring) and [Detection](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Alerts-and-Detection).

Previous: [Dashboard and navigation](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Dashboard) · Section: [User guide](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/User-Guide) · Next: [Bluetooth Low Energy monitoring](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/BLE-Monitoring)
