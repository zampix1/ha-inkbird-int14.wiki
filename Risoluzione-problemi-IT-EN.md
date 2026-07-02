# Risoluzione problemi / Troubleshooting

## IT - BLE non si collega

Controlla:

- il profilo modello scelto e' quello giusto;
- la station e' accesa;
- Home Assistant vede un Bluetooth adapter o proxy;
- la station e' abbastanza vicina;
- non ci sono troppe connessioni BLE concorrenti;
- il transport mode non e' `Wi-Fi LAN only` o `Wi-Fi cloud only`.

Prova:

1. seleziona `BLE only`;
2. attendi uno snapshot;
3. controlla `BLE Auth OK`;
4. torna ad `Auto` se usi LAN per lo stato stabile.

Se stai provando un profilo sperimentale o catalogato, controlla anche le entita diagnostiche `Configured Model`, `Model Support Status`, `Physical Probe Count`, `Expected Temperature Channel Count` e `Mapped Live Temperature Channel Count`. Se sono sbagliate, il problema parte dal setup, non dal Bluetooth.

## EN - BLE does not connect

Check:

- the selected model profile is correct;
- the station is powered on;
- Home Assistant sees a Bluetooth adapter or proxy;
- the station is close enough;
- there are not too many concurrent BLE connections;
- transport mode is not `Wi-Fi LAN only` or `Wi-Fi cloud only`.

Try:

1. select `BLE only`;
2. wait for a snapshot;
3. check `BLE Auth OK`;
4. switch back to `Auto` if LAN is your stable transport.

If you are testing an experimental or cataloged profile, also check the `Configured Model`, `Model Support Status`, `Physical Probe Count`, `Expected Temperature Channel Count` and `Mapped Live Temperature Channel Count` diagnostic entities. If those are wrong, the problem starts in setup rather than Bluetooth.

## IT - LAN non funziona

Controlla:

- host/IP corretto;
- device ID corretto;
- local key corretta;
- protocol version, di solito `3.5`;
- station e Home Assistant sulla stessa rete raggiungibile;
- firewall/VLAN IoT.

Se la key non e' corretta, la connessione puo' sembrare raggiungibile ma non decodificare i DP.

## EN - LAN does not work

Check:

- correct host/IP;
- correct device ID;
- correct local key;
- protocol version, usually `3.5`;
- station and Home Assistant can reach each other;
- firewall/IoT VLAN rules.

With a wrong key the device may be reachable but DP decoding can fail.

## IT - Batterie sonde sempre 100%

Questo puo' essere normale per alcuni stati/firmware della station.

Guarda:

- `Battery Report Quality`;
- charging delle sonde;
- freshness del dato batteria;
- se le sonde sono nella base o in uso.

Se il plateau resta anche con sonde in uso, apri una Discussion con log redatti.

## EN - Probe batteries always 100%

This can be normal for some station states/firmware versions.

Check:

- `Battery Report Quality`;
- probe charging state;
- battery data freshness;
- whether probes are docked or in use.

If the plateau remains while probes are in use, open a Discussion with redacted logs.

## IT - Dopo update HACS non cambia nulla

Dopo aver aggiornato un custom component devi riavviare Home Assistant. Un semplice reload spesso non ricarica codice Python gia' importato.

## EN - Nothing changes after HACS update

After updating a custom component you must restart Home Assistant. A simple reload often does not reload already imported Python code.
