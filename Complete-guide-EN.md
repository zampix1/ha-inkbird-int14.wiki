# Complete guide EN

This page explains how to use `ha-inkbird-int14` with Home Assistant and what the integration can realistically provide.

## Models and profiles

The main target is still the Inkbird INT-14 / INT-14-BW station with wireless probes and Wi-Fi/Bluetooth support. That is the device tested with real live readings.

The component is no longer hardwired as if INT-14 were the only member of the family. During setup you choose a model profile. The profile tells Home Assistant how many physical probes and expected temperature channels exist, which transports make sense and which commands should be blocked.

In practice:

- INT-14-BW: tested;
- INT-14P, INT-12, INT-12I and INT-11I: experimental;
- INT-14S, INT-12E, INT-11P, INT-11S, INT-31 and INT-33: cataloged, with expected probe/channel layout but not yet reliable live reads.

The [[Model profiles|Profili-modello]] page keeps the current list.

Behavior may vary depending on:

- hardware revision;
- firmware version;
- station Wi-Fi state;
- distance from the Bluetooth adapter or Bluetooth proxy;
- station and probe battery state;
- probes inserted, charging or disconnected.

If you have a similar but not identical model, open a Discussion with the exact model, firmware version and symptoms. For experimental profiles, even a clean "this does not work yet" report is useful if the logs are redacted.

## Architecture

The integration is hybrid and local-first. In plain terms: it tries to stay local when it can, without pretending that every device state comes from the same path.

It uses local paths whenever possible:

- local BLE for snapshots, state, battery and supported commands;
- local Tuya LAN for Wi-Fi station polling and mapped writes when `host`, `device_id` and `local_key` are configured;
- optional experimental read-only cloud history.

There are no cloud writes. Full cloud live control is not supported.

## HACS installation

1. Open HACS.
2. Open Custom repositories.
3. Add:

```text
https://github.com/zampix1/ha-inkbird-int14
```

4. Category: Integration.
5. Install.
6. Restart Home Assistant.
7. Add the integration from Settings -> Devices & services.

## BLE setup

BLE does not require a cloud account or local key.

Home Assistant must be able to reach the station over Bluetooth:

- a USB Bluetooth adapter attached to Home Assistant;
- an ESPHome Bluetooth proxy near the thermometer;
- another Bluetooth proxy supported by Home Assistant.

If the Home Assistant server is far away from the cooking area, an ESPHome Bluetooth proxy near the thermometer is often more useful than a USB dongle in the server rack.

## BLE authentication

BLE sessions perform a local challenge/response before snapshots and command readback.

This does not use user credentials. It only moves the local BLE session into the state expected by the station.

Useful diagnostic entities:

- `BLE Auth OK`;
- `Last BLE Auth Error`;
- `Last BLE Auth Ack`;
- `Last BLE Auth Request Epoch`;
- `Last BLE Auth Ack Epoch`.

If `BLE Auth OK` is `True`, the local BLE session was authenticated.

## Tuya LAN setup

To use the station over local Wi-Fi, provide:

- station host or IP;
- device ID;
- local key;
- protocol version, usually `3.5`;
- poll interval.

These values are private and must not be posted in public issues or screenshots.

LAN is useful for stable polling when the station is connected to Wi-Fi. In `Auto`, the integration prefers LAN when the LAN configuration is complete.

## Transport modes

`Auto`

Uses the most practical transport. If LAN is configured, it tends to use LAN instead of keeping BLE connected continuously.

`BLE only`

Forces BLE snapshots and supported local commands. Useful for testing or Bluetooth-only operation.

`Wi-Fi LAN only`

Uses only local Tuya LAN. Requires a correct host, device ID and local key.

`Wi-Fi cloud only`

Uses only the optional experimental read-only cloud history.

## Main entities

The integration usually exposes:

- station/base temperature;
- core temperature for the probes declared by the selected profile;
- ambient temperature for the probes declared by the selected profile, when available;
- probe connection/charging/paired state;
- station battery;
- probe batteries when reported by the station;
- active transport state;
- LAN/cloud/BLE state;
- target high/low;
- timers;
- pre-alarm;
- calibration;
- C/F unit;
- display/backlight.

Many raw or fragile entities are diagnostic or disabled by default. That is intentional: the default dashboard should stay readable, while the noisy details are still there when you need to debug.

## Probe battery stuck at 100%

Authenticated local BLE testing showed that the station may keep reporting all probes as 100%, even when that is unlikely to be the real battery level.

For that reason the integration:

- keeps fresh numeric values available;
- does not hide the value;
- exposes `Battery Report Quality`;
- exposes diagnostic `suspect` sensors/binary sensors.

If you see `suspect_probe_100_plateau`, the station reported a suspicious plateau. Home Assistant is not inventing or correcting the value.

## Supported writes

Local writes use LAN when available and BLE when the selected transport allows it.

Expected commands:

- C/F unit;
- display/backlight;
- target temperature;
- pre-alarm;
- timer;
- timer reset;
- calibration.

Writes may depend on firmware and radio state. After a write, check readback or the station UI.

## Experimental cloud history

Cloud history is:

- optional;
- disabled by default;
- read-only;
- limited to DP109 history;
- never used for writes.

Do not post cloud credentials in public issues.

## Privacy

Do not publish:

- real BLE address;
- real LAN IP;
- local key;
- device ID;
- token;
- API secret;
- screenshots with private data;
- entity IDs if they contain personal names.

Use placeholders such as:

```text
AA:BB:CC:DD:EE:FF
192.0.2.10
example-device-id
example-local-key
```

## Comments and support

Use Discussions for general questions and feedback:

<https://github.com/zampix1/ha-inkbird-int14/discussions>

Use Issues for reproducible bugs:

<https://github.com/zampix1/ha-inkbird-int14/issues>

Please include:

- exact model;
- firmware if visible;
- selected transport;
- redacted logs;
- expected result;
- observed result.
