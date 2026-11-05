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

Cook Control 1.2.1 uses **INT-14-BW and multiple IHT-2PB thermometers together**.
Each keeps its own targets, food names and alerts. INT shows four food/ambient
probes; each IHT has its built-in tip and two wired probes, through the separate
IHT integration. Echo announcements use Alexa Media Player; LG alerts are silent
text popups on a separate output.

Switching thermometer changes only the view. Cooks and reminders continue on
the other devices. History keeps named sessions, graphs, target changes and
CSV/JSON exports. The dashboard does not write the thermometer's own alarms.

[Download Cook Control 1.2.1 preview](https://github.com/zampix1/ha-inkbird-int14/releases/download/v0.2.12-rc.1/inkbird-cook-control-1.2.1.zip).
This is an optional manual package, not something HACS installs automatically.
It also works with the stable integration: you do not need to install the
Bluetooth beta just because the ZIP is attached to that release.

La [guida italiana](https://github.com/zampix1/ha-inkbird-int14/blob/main/examples/cook_control/README.it.md)
spiega dove copiare i file e come aggiornare senza perdere le impostazioni.
Puoi usare station e IHT insieme: cambiare vista non azzera nulla e non ferma
gli avvisi. Nell'aggiornamento usa la nuova strategia `custom:inkbird-cook-control`:
evita di riaprire la vecchia interfaccia rimasta in memoria. La guida include
anche i passaggi per chi vede ancora l'avviso di azzeramento della versione 1.1.0.

La 1.2.1 sostituisce lo ZIP 1.2.0, ritirato dopo l'audit. Sotto ogni sonda
trovi stallo e riposo; gli invii Echo/TV hanno esiti separati e non bloccano
le altre cotture. Le tue soglie e destinazioni vengono conservate.
I test automatici e l'installazione su HA sono verificati; manca ancora la
prova di superamento soglia sui tre termometri accesi con conferma Echo/TV.

Current stable integration: **v0.2.11**. It keeps the v0.2.10 thermometer runtime.
Its optional Cook Control 1.2.0 ZIP was withdrawn; use the 1.2.1 preview above.
Pending INT-12-BW /
INT-11I-B Bluetooth changes remain on the development branch, not this stable
release. See the [release notes](https://github.com/zampix1/ha-inkbird-int14/releases)
and [dashboard test results](https://github.com/zampix1/ha-inkbird-int14/blob/main/examples/cook_control/VALIDATION.md).
