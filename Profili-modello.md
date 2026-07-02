# Profili modello / Model profiles

## IT - Perche esistono i profili

Siamo partiti dall'INT-14-BW perche avevamo hardware, app, traffico BLE/LAN e letture live da confrontare. Poi dal reverse dell'app Inkbird e' emerso che diversi modelli recenti condividono una base simile: servizi BLE `ff00`, comandi parenti, concetto station/probe, preset, timer, target e stato batteria.

Non sarebbe serio pubblicarli tutti come "supportati" solo perche somigliano. Per questo il componente ora usa i profili:

- `INT-14-BW` resta il profilo testato;
- i modelli vicini entrano come sperimentali;
- i modelli visti nell'app ma non ancora portati restano catalogati.

Il profilo dice a Home Assistant quante sonde aspettarsi, che nome modello mostrare, quali trasporti abilitare e quali comandi bloccare per evitare scritture su canali inesistenti.

## IT - Stato attuale

| Profilo | Modello app | Sonde | Stato |
| --- | --- | ---: | --- |
| `int14_bw` | `INT-14-BW` | 4 | testato |
| `int14_bw_wh` | `INT-14-BW_WH` | 4 | sperimentale |
| `ing14` | `ING14` | 4 | sperimentale |
| `int14s_bw` | `INT-14S-BW` | 4 | sperimentale |
| `int14p_bw` | `INT-14P-BW` | 4 | sperimentale |
| `int12_bw` | `INT-12-BW` | 2 | sperimentale |
| `int12i_bw` | `INT-12I-BW` | 2 | sperimentale |
| `int12e_bw` | `INT-12E-BW` | 2 | sperimentale |
| `int11i_b` | `INT-11I-B` | 1 | sperimentale |
| `int11p_b` | `INT-11P-B` | 1 | catalogato, non ancora live |
| `int11s_b` | `INT-11S-B` | 1 | catalogato, non ancora live |
| `int31_bw` | `INT-31-BW` | 1 | catalogato, non ancora live |
| `int33_bw` | `INT-33-BW` | 3 | catalogato, non ancora live |

INT-11S-B, INT-31-BW e INT-33-BW sono selezionabili per raccogliere report puliti, ma non hanno ancora parser live, LAN, cloud history o write abilitate. INT-22, INT-54, ING22, GB22 e altre varianti INT-31/INT-33 compaiono nell'app recente, ma non sono ancora esposti nel config flow. Prima servono frame live o almeno una mappa piu solida di numero sonde, payload batteria/stato e differenze nei comandi.

## IT - Cosa cambia scegliendo un profilo

- INT-12 crea entita per 2 sonde, non per 4.
- INT-11 crea entita per 1 sonda.
- INT-33 crea entita per 3 sonde, ma resta catalogato finche non abbiamo catture vere.
- Le write vengono bloccate se provi a usare una sonda che quel profilo non ha.
- LAN/cloud vengono abilitate solo se il profilo le dichiara sensate.
- Le diagnostiche batteria valutano il plateau 100% in base al numero reale di sonde.

Quello che non cambia ancora e' il cuore del parser: molte mappe derivano dall'INT-14. Ecco perche i profili non testati sono marcati senza ambiguita.

## IT - Come validare un modello

Per test veloci o dubbi sul profilo usa il form Discussion:

<https://github.com/zampix1/ha-inkbird-int14/discussions/new?category=q-a>

Per bug riproducibili usa il form Issue:

<https://github.com/zampix1/ha-inkbird-int14/issues/new?template=model_validation_report.yml>

La pagina [[Report validazione modello|Model-validation-report]] spiega cosa includere e cosa redigere prima di pubblicare.

## EN - Why profiles exist

The project started with INT-14-BW because that was the device we could test against: hardware, Android app behavior, BLE/LAN traffic and live readings.

While reversing the Inkbird app, several newer models turned out to share a similar base: `ff00` BLE services, related commands, station/probe concepts, presets, timers, targets and battery/state reporting.

It would be misleading to call all of them supported just because they look related. Profiles are the middle ground:

- `INT-14-BW` is tested;
- close relatives are experimental;
- models seen in the app but not yet ported are cataloged only.

The profile tells Home Assistant how many probes to create, which model name to show, which transports make sense and which writes should be blocked.

## EN - Current status

| Profile | App model | Probes | Status |
| --- | --- | ---: | --- |
| `int14_bw` | `INT-14-BW` | 4 | tested |
| `int14_bw_wh` | `INT-14-BW_WH` | 4 | experimental |
| `ing14` | `ING14` | 4 | experimental |
| `int14s_bw` | `INT-14S-BW` | 4 | experimental |
| `int14p_bw` | `INT-14P-BW` | 4 | experimental |
| `int12_bw` | `INT-12-BW` | 2 | experimental |
| `int12i_bw` | `INT-12I-BW` | 2 | experimental |
| `int12e_bw` | `INT-12E-BW` | 2 | experimental |
| `int11i_b` | `INT-11I-B` | 1 | experimental |
| `int11p_b` | `INT-11P-B` | 1 | cataloged, no live reads yet |
| `int11s_b` | `INT-11S-B` | 1 | cataloged, no live reads yet |
| `int31_bw` | `INT-31-BW` | 1 | cataloged, no live reads yet |
| `int33_bw` | `INT-33-BW` | 3 | cataloged, no live reads yet |

INT-11S-B, INT-31-BW and INT-33-BW are selectable for clean validation reports, but they do not have live parsing, LAN, cloud history or writes enabled yet. INT-22, INT-54, ING22, GB22 and additional INT-31/INT-33 variants are visible in the newer app code, but they are not exposed in the setup flow yet. They need live frames or a stronger map of probe count, battery/state payloads and command differences first.

## EN - What a profile changes

- INT-12 creates entities for 2 probes, not 4.
- INT-11 creates entities for 1 probe.
- INT-33 creates entities for 3 probes, but remains cataloged until real captures exist.
- Writes are blocked if the selected profile does not have that probe.
- LAN/cloud paths are enabled only when the profile declares them meaningful.
- Battery diagnostics judge the 100% plateau using the profile's probe count.

The core parser is still mostly INT-14-derived. That is why untested profiles are clearly marked as experimental.

## EN - How to validate a model

For quick tests or profile doubts, use the Discussion form:

<https://github.com/zampix1/ha-inkbird-int14/discussions/new?category=q-a>

For reproducible bugs, use the Issue form:

<https://github.com/zampix1/ha-inkbird-int14/issues/new?template=model_validation_report.yml>

The [[Model validation report|Model-validation-report]] page explains what to include and what to redact before posting.
