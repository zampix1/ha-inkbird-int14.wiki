# Inkbird INT-14 Home Assistant integration

Wiki for `ha-inkbird-int14`, a Home Assistant custom integration for Inkbird INT-14 class thermometers.

## Italiano

- [[Guida completa IT|Guida-completa-IT]]
- [[Matrice funzioni|Matrice-funzioni]]
- [[Risoluzione problemi IT EN|Risoluzione-problemi-IT-EN]]

Per domande, feedback e commenti usa la sezione Discussions del repository:

<https://github.com/zampix1/ha-inkbird-int14/discussions>

Per bug riproducibili usa Issues:

<https://github.com/zampix1/ha-inkbird-int14/issues>

## English

- [[Complete guide EN|Complete-guide-EN]]
- [[Feature matrix|Matrice-funzioni]]
- [[Troubleshooting IT EN|Risoluzione-problemi-IT-EN]]

Use repository Discussions for questions, feedback and comments:

<https://github.com/zampix1/ha-inkbird-int14/discussions>

Use Issues for reproducible bugs:

<https://github.com/zampix1/ha-inkbird-int14/issues>

## Project position

This integration is local-first and hybrid:

- local BLE for snapshots and supported local commands;
- local Tuya LAN for Wi-Fi station polling and mapped writes when the user provides host, device ID and local key;
- optional experimental read-only cloud history;
- no cloud live control;
- no cloud writes.

This project is not affiliated with Inkbird.
