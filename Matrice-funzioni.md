# Matrice funzioni / Feature matrix

## Italiano

| Funzione app Inkbird | Stato Home Assistant | Trasporto | Note |
| --- | --- | --- | --- |
| Scelta profilo modello | Supportata | Config flow | INT-14 testato; profili affini sperimentali o catalogati |
| Temperatura station | Supportata | BLE, LAN, cloud history parziale | Cloud solo storico |
| Temperatura core sonde | Supportata in base al profilo | BLE, LAN, cloud history parziale | INT-14: 4 sonde; INT-12: 2; INT-11/31: 1; INT-33: 3 |
| Temperatura ambiente sonde | Supportata quando riportata | BLE, LAN | Alcuni firmware possono non aggiornarla sempre |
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
| INT-11S/31/33 | Esposti solo come catalogati | Config flow | Nessun parser live o write finche non arrivano catture |
| INT-22/54 e varianti | Catalogati, non esposti | Nessuno | Servono catture/prove prima del config flow |

## English

| Inkbird app feature | Home Assistant status | Transport | Notes |
| --- | --- | --- | --- |
| Model profile selection | Supported | Config flow | INT-14 tested; related profiles experimental or cataloged |
| Station temperature | Supported | BLE, LAN, partial cloud history | Cloud is history only |
| Probe core temperature | Supported according to profile | BLE, LAN, partial cloud history | INT-14: 4 probes; INT-12: 2; INT-11/31: 1; INT-33: 3 |
| Probe ambient temperature | Supported when reported | BLE, LAN | Some firmware may not update it continuously |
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
| INT-11S/31/33 | Exposed as cataloged only | Config flow | No live parser or writes until captures exist |
| INT-22/54 and variants | Cataloged, not exposed | None | Needs captures/testing before setup flow exposure |
