# Inkbird INT Home Assistant integration

Wiki for `ha-inkbird-int14`, a Home Assistant custom integration for modern Inkbird INT food thermometers.

Inkbird INT is available in the **default HACS catalog**. Search for **Inkbird INT** directly; adding a custom repository is no longer required.

<p align="center">
  <img src="https://raw.githubusercontent.com/zampix1/ha-inkbird-int14/main/docs/images/int14-product.jpg" alt="Inkbird INT-14-BW station and wireless probes" width="420">
</p>

The short version: INT-14-BW is the fully tested baseline. INT-14S-BW and INT-12E-BW have community-validated read-only BLE support thanks to patient real-device testers. INT-11I-B has experimental community-tested GATT reads. The remaining INT-12, INT-31, INT-33 and INT-11 profiles still need real-world feedback before they can be called supported.

Modern INT probes can expose multiple temperature channels per physical probe. The wiki and diagnostics now separate physical probes from expected temperature channels, so cataloged profiles can describe their shape without pretending live parsing is already complete.

## Italiano

- [[Guida completa IT|Guida-completa-IT]]
- [[Dashboard INT-12E-BW|Dashboard-INT12E]]
- [[Profili modello|Profili-modello]]
- [[Report validazione modello|Model-validation-report]]
- [[Matrice funzioni|Matrice-funzioni]]
- [[Risoluzione problemi IT EN|Risoluzione-problemi-IT-EN]]

Per domande, feedback e commenti usa la sezione Discussions del repository:

<https://github.com/zampix1/ha-inkbird-int14/discussions>

Thread principale per validare modelli INT affini:

<https://github.com/zampix1/ha-inkbird-int14/discussions/1>

Per bug riproducibili usa Issues:

<https://github.com/zampix1/ha-inkbird-int14/issues>

## English

- [[Complete guide EN|Complete-guide-EN]]
- [[INT-12E-BW dashboard|Dashboard-INT12E]]
- [[Model profiles|Profili-modello]]
- [[Model validation report|Model-validation-report]]
- [[Feature matrix|Matrice-funzioni]]
- [[Troubleshooting IT EN|Risoluzione-problemi-IT-EN]]

Use repository Discussions for questions, feedback and comments:

<https://github.com/zampix1/ha-inkbird-int14/discussions>

Main thread for validating related INT models:

<https://github.com/zampix1/ha-inkbird-int14/discussions/1>

Use Issues for reproducible bugs:

<https://github.com/zampix1/ha-inkbird-int14/issues>

## Project position

This integration is local-first and hybrid:

- local BLE for snapshots and supported local commands;
- local Tuya LAN for Wi-Fi station polling and mapped writes when the user provides host, device ID and local key;
- optional experimental read-only cloud history;
- no cloud live control;
- no cloud writes.

It is not trying to hide the rough edges. Battery values, BLE availability and some writes depend on what the station firmware actually reports. When the device gives suspicious data, the integration tries to show that clearly instead of pretending the value is perfect.

This project is not affiliated with Inkbird.

Current stable release: **v0.2.9**. It adds photos of the community-tested models to the GitHub/HACS page, alongside the refreshed installation guides from v0.2.8. Runtime support is unchanged from v0.2.7, which fixes Options and transport reconfiguration on current Home Assistant versions. INT-12E-BW support has been included in stable releases since v0.2.6.
