[Home](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Home) › [Operations](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Operations) › Security and privacy

# Security and privacy

> **Experimental project:** WiFi Sentinel exists to explore and understand the ESP32-C6 and its Wi-Fi/BLE capabilities. It is not a production-capable security solution and does not conform to expected secure design practices. Do not rely on it as your sole security monitor or expose its dashboard/API to untrusted networks. The known limitations below are part of this experimental scope.

## Intended use

WiFi Sentinel is a **passive security observation** prototype for wireless networks the operator is authorised to monitor. It performs no injection, disconnection, cracking, association or active network interference. It should not be positioned as a professional validated WIDS without independent hardware/field testing.

## Threat model

**Assets:** RF observations, sensor identifiers, local workstation/Pi, MAC/BSSID and BLE advertiser identifiers, SSIDs, BLE names/services/manufacturer
data, raw advertising bytes, timestamps, alerts, analyst decisions.

**Trust boundaries:** untrusted Wi-Fi/BLE air interfaces -> ESP receive driver
and advertisement parser -> USB device/serial event stream -> collector validator
-> SQLite -> web API/browser. Attackers may forge management frames or BLE advertisements, impersonate
addresses/names/services, rotate BLE addresses, flood capture queues, tamper with
hardware, or cause serial corruption.

**Controls implemented:** bounded Wi-Fi and BLE queues, management-only Wi-Fi
selection, up to 31 raw BLE advertising-data bytes, strict event validation,
parameterized event queries, loopback web binding by default, default 7-day
observation/alert retention, independent BLE record caps and bounded caches,
passive-only radio paths, and synthetic test mode.

**Limitations / residual risk:** physical USB ports are untrusted input; telemetry is **not cryptographically authenticated**; valid-looking malicious events could mislead analysts. Dashboard has **no login/role-based access controls or TLS**. Database unencrypted by app (rely on encrypted host storage/permissions). No signed firmware/secure boot configuration supplied. No authenticated OTA updates. The app is intended for a trusted single-user machine, not an internet-facing service.

## Deployment policy

The Configuration dialog adds authenticated write endpoints. A private
configuration key (stored beside the database) and same-origin requests are
required to change settings. Read endpoints remain unauthenticated. Use TLS or
SSH forwarding when the network is not trusted; see
[configuration access](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Configuration-Reference). The key does not encrypt HTTP.

- Do not expose the HTTP listener to public interfaces. Bind to 127.0.0.1 and use an SSH tunnel for remote browsing, or deploy an authenticated TLS proxy after security review.
- Restrict local OS read/write access to the sensor serial port, `.env`, SQLite DB and backup files.
- Do not set `WIDS_HOST=0.0.0.0` without adding authentication, network isolation and transport security.
- Keep the Pi and ESP-IDF/toolchains updated from trusted sources and review dependency changes.
- Protect the UI/host from a malicious USB device; only attach trusted hardware and monitor operating-system logs.
- Retain minimal identifiable data; Wi-Fi/BLE addresses, names, service/manufacturer data and times may identify
  people, locations or devices. Establish a lawful basis and privacy notice if relevant.
- Review false-positive and false-negative cases. Deauthentication reason codes and MAC addresses are not authenticated proof of an actor.
- No active containment is included; route alerts to human investigation.

## Vulnerability reporting

Open a private security advisory in your own GitHub fork/repository or contact the maintainer privately; do not post exploit details with hardware/network identifiers in public issues.

## Dependencies and supply chain

Vendor lookup uses an attributed local prefix snapshot plus bounded, cached
MACLookup requests containing only a 24-bit vendor prefix. No observed full MAC,
SSID or alert is uploaded. Local/administered addresses are not queried as
hardware-vendor identities. Random BLE addresses never trigger a vendor request
from the BLE dialog, even if their prefix bits resemble a registered MAC.
Bluetooth company IDs are not resolved using the MAC registry. See [lookup privacy and limitations](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/MAC-and-Vendor-Details).

The Python package uses broad compatible semver ranges rather than a lockfile in this prototype. For deployment, lock vetted dependency versions, record SHA256 hashes, enable dependabot/renovate only with code review, and scan SBOMs. Firmware toolchain needs installation from official Espressif channels. Recent PRs reported no configured GitHub CI checks; run collector/browser tests
locally and compile firmware separately.

## BLE-specific privacy and coverage

Passive scanning does not pair, connect, advertise or transmit scan requests.
Legacy advertisements can still contain persistent identifiers, names and
manufacturer/service data; the retained raw bytes are exposed by unauthenticated
read endpoints and included in backups. Apply the BLE retention/record limits,
restrict dashboard access and redact exported observations before sharing.
BLE private addresses rotate and public addresses can be spoofed; neither a rule
match nor a company identifier proves a device's owner or identity. The C6 shared
radio can miss Wi-Fi and BLE traffic. See [BLE monitoring](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/BLE-Monitoring).

## BLE explorer annotations and approximate range

Aliases/notes are persistent local annotations protected by the configuration key
and same-origin checks for writes. They remain after observation expiry, so erase
unneeded annotations explicitly. They are exposed to unauthenticated readers and
included in database backups. Untrusted names/notes/registry strings are rendered
as text. Labels are not transferred between sensors or address types; address
reuse/spoofing can still mislead an operator annotation.

Readable company/service assignments use an offline SIG snapshot; no observations
are uploaded. An assignment is not proof of hardware manufacture or ownership.
RSSI-derived distance is an illustrative model without verified calibration or
physical accuracy; do not interpret it as precise location or identity evidence.
See [BLE explorer](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/BLE-Explorer) and [ranging](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/BLE-RSSI-Ranging).

---

Current source reference: [Release 1.3 document](https://github.com/PurpleSentinel/WiFi-Sentinel/blob/v1.3.0/SECURITY.md).

Previous: [Upgrades and releases](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Upgrades-and-Releases) · Section: [Operations](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Operations)

## System health and storage

The **System** toolbar button between Configuration and Status shows host resources, collector uptime and read-only capture/vendor database metrics. Reads are unauthenticated, SQL snapshots are cached for 15 seconds, and Pause stops automatic refreshes. See [System health, API, metric definitions and limits](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/System).

## Retention-age purge

**System → Purge** opens a separate one-time deletion workflow. It previews selected categories and UTC cutoffs, requires the configuration key and typed confirmation, and reports batch progress. Preview is read-only; deletion is permanent. See [Data purge: controls, API, backup and recovery](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Data-Purge).

## Automatic retention controls

**Configuration → Retention** sets ongoing Wi-Fi/BLE age limits, automatic age deletion, interval and BLE record cap. A read-only preview shows UTC cutoffs before a key-protected save; shorter limits require typed confirmation. See [Automatic retention: policy, status, API and limits](https://github.com/PurpleSentinel/WiFi-Sentinel/wiki/Automatic-Retention).
