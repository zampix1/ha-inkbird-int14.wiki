# Inkbird INT Home Assistant integration

Wiki for `ha-inkbird-int14`, a Home Assistant custom integration for modern Inkbird INT food thermometers.

Inkbird INT is available in the **default HACS catalog**. Search for **Inkbird INT** directly; adding a custom repository is no longer required.

<p align="center">
  <img src="https://raw.githubusercontent.com/zampix1/ha-inkbird-int14/main/docs/images/int14-product.jpg" alt="Inkbird INT-14-BW station and wireless probes" width="420">
</p>

The short version: INT-14-BW is the fully tested baseline. INT-14S-BW and INT-12E-BW have community-validated read-only BLE support thanks to patient real-device testers. INT-11I-B has experimental community-tested GATT reads. The remaining INT-12, INT-31, INT-33 and INT-11 profiles still need real-world feedback before they can be called supported.

Modern INT probes can expose multiple temperature channels per physical probe. The wiki and diagnostics now separate physical probes from expected temperature channels, so cataloged profiles can describe their shape without pretending live parsing is already complete.

## Italiano

- [Cook Control: installazione e aggiornamento](https://github.com/zampix1/ha-inkbird-int14/blob/main/examples/cook_control/README.it.md)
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

- [Cook Control: installation and upgrades](https://github.com/zampix1/ha-inkbird-int14/blob/main/examples/cook_control/README.md)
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

## Cook Control

Cook Control 1.1.0 lets you choose an **INT-14-BW or IHT-2PB** already configured
in Home Assistant. INT shows four food/ambient probes; IHT shows its built-in tip
and two wired probes, through the separate IHT integration. Echo announcements
use Alexa Media Player. LG TV alerts are silent text popups.

It follows one cook at a time. A confirmed switch to another thermometer clears
the old HA targets and disarms alerts; upgrading with the same device keeps your
settings. The dashboard does not write the thermometer's own alarms.

[Download Cook Control 1.1.0](https://github.com/zampix1/ha-inkbird-int14/releases/download/v0.2.11-beta.4/inkbird-cook-control-1.1.0.zip).
This is an optional manual package, not something HACS installs automatically.
It also works with the stable integration: you do not need to install the
Bluetooth beta just because the ZIP is attached to that release.

La [guida italiana](https://github.com/zampix1/ha-inkbird-int14/blob/main/examples/cook_control/README.it.md)
spiega dove copiare i file e come aggiornare senza perdere le impostazioni.
Il selettore segue una sola cottura: cambiare termometro richiede conferma e
azzera le vecchie soglie HA. Un normale aggiornamento le conserva.

Current stable integration: **v0.2.10**. It introduced the optional INT-14-BW
dashboard. **v0.2.11-beta.4** publishes Cook Control 1.1.0 alongside the ongoing
INT-12-BW / INT-11I-B Bluetooth tests; it does not promote those reconnect changes
to stable. See the [release notes](https://github.com/zampix1/ha-inkbird-int14/releases)
and [dashboard test results](https://github.com/zampix1/ha-inkbird-int14/blob/main/examples/cook_control/VALIDATION.md).
