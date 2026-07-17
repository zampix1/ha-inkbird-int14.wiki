# Dashboard INT-12E-BW / INT-12E-BW dashboard

## Italiano

Nexus1212 ha condiviso questa dashboard dopo i test BLE su hardware reale:

![Dashboard INT-12E-BW](https://raw.githubusercontent.com/zampix1/ha-inkbird-int14/main/docs/images/community/int12e-dashboard.png)

La card mette le cinque temperature direttamente sopra la sonda, poi aggiunge batteria, tile e grafici storici. Usa soltanto card standard di Home Assistant.

La guida completa, le due immagini delle probe e uno YAML ripulito sono nel repository:

- [guida dashboard](https://github.com/zampix1/ha-inkbird-int14/blob/main/docs/int12e_dashboard.md)
- [YAML di esempio](https://github.com/zampix1/ha-inkbird-int14/blob/main/docs/examples/int12e_probe_dashboard.yaml)

Devi sostituire gli `entity_id` di esempio con quelli della tua installazione e copiare l'immagine scelta in `/config/www/`.

`Food 4` e' confermato come sensore sulla punta. Le posizioni di `Food 1-3` mostrate nella grafica seguono il layout community e non sono ancora una mappatura fisica controllata completa.

## English

Nexus1212 shared this dashboard after testing the BLE implementation on real hardware.

It places all five temperatures directly over the probe image, followed by battery, entity tiles and history graphs. It uses standard Home Assistant cards only.

The full instructions, both probe images and sanitized YAML are available in the repository:

- [dashboard guide](https://github.com/zampix1/ha-inkbird-int14/blob/main/docs/int12e_dashboard.md)
- [example YAML](https://github.com/zampix1/ha-inkbird-int14/blob/main/docs/examples/int12e_probe_dashboard.yaml)

Replace the example entity IDs with your own and copy the selected probe image into `/config/www/`.

`Food 4` is confirmed as the tip sensor. The displayed `Food 1-3` positions follow the community layout and are not yet a completed controlled physical mapping.

Source: [Nexus1212's Discussion post](https://github.com/zampix1/ha-inkbird-int14/discussions/3#discussioncomment-17664834).
