# Matrice funzioni / Feature matrix

## Italiano

| Funzione app Inkbird | Stato Home Assistant | Trasporto | Note |
| --- | --- | --- | --- |
| Temperatura station | Supportata | BLE, LAN, cloud history parziale | Cloud solo storico |
| Temperatura core sonda 1-4 | Supportata | BLE, LAN, cloud history parziale | Dipende da sonde connesse |
| Temperatura ambiente sonda 1-4 | Supportata quando riportata | BLE, LAN | Alcuni firmware possono non aggiornarla sempre |
| Batteria station | Supportata | BLE/LAN quando riportata | Valore station-reported |
| Batteria sonde | Supportata con diagnostica qualita' | BLE/LAN quando riportata | Plateau 100% marcato come sospetto |
| Stato charging sonde | Supportato quando riportato | BLE/LAN | Utile per interpretare batteria |
| Stato paired/connect sonde | Supportato quando riportato | BLE/LAN | Dipende da stato radio |
| Target temperatura | Supportato | LAN, BLE quando possibile | Write locale |
| Calibrazione | Supportata | LAN, BLE quando possibile | Verificare readback |
| Timer | Supportato | LAN, BLE quando possibile | Alcuni valori anomali vengono scartati |
| Pre-alarm | Supportato | LAN, BLE quando possibile | Firmware-dependent |
| Unita' C/F | Supportata | LAN, BLE quando possibile | Write locale |
| Backlight/display | Supportato | LAN, BLE quando possibile | Write locale |
| Cloud live completo | Non supportato | Nessuno | Non esposto volutamente |
| Cloud write | Non supportato | Nessuno | Non previsto nel candidate pubblico |
| Cloud history DP109 | Sperimentale, read-only | Cloud | Disabilitato di default |
| ESPHome BLE proxy | Documentato, non richiesto | BLE proxy HA | Non e' un repo separato |

## English

| Inkbird app feature | Home Assistant status | Transport | Notes |
| --- | --- | --- | --- |
| Station temperature | Supported | BLE, LAN, partial cloud history | Cloud is history only |
| Probe 1-4 core temperature | Supported | BLE, LAN, partial cloud history | Depends on connected probes |
| Probe 1-4 ambient temperature | Supported when reported | BLE, LAN | Some firmware may not update it continuously |
| Station battery | Supported | BLE/LAN when reported | Station-reported value |
| Probe batteries | Supported with quality diagnostics | BLE/LAN when reported | 100% plateau is flagged as suspicious |
| Probe charging state | Supported when reported | BLE/LAN | Helps interpret battery readings |
| Probe paired/connect state | Supported when reported | BLE/LAN | Depends on radio state |
| Temperature targets | Supported | LAN, BLE when possible | Local write |
| Calibration | Supported | LAN, BLE when possible | Verify readback |
| Timer | Supported | LAN, BLE when possible | Implausible timer values may be rejected |
| Pre-alarm | Supported | LAN, BLE when possible | Firmware-dependent |
| C/F unit | Supported | LAN, BLE when possible | Local write |
| Backlight/display | Supported | LAN, BLE when possible | Local write |
| Full cloud live | Not supported | None | Intentionally not exposed |
| Cloud write | Not supported | None | Not part of the public candidate |
| Cloud history DP109 | Experimental, read-only | Cloud | Disabled by default |
| ESPHome BLE proxy | Documented, not required | HA BLE proxy | Not published as a separate repo |
