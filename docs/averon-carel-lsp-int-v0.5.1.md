# AVERON Heat Pump v0.5.1 — CAREL + LSP-INT

Commissioning package: [averon-carel-lsp-int-live-v0.5.1.yaml](../packages/averon-carel-lsp-int-live-v0.5.1.yaml). LSP-INT firmware v1.4.0: https://github.com/averonoffgrid/lsp-int-dioaio/tree/release/v1.4.0 . Original CAREL v0.4.0 remains available.

## Install

Replace the entire local packages section with:
```yaml
packages:
  averon_heatpump:
    url: https://github.com/averonoffgrid/averon-heatpump-esp32
    ref: main
    files:
      - packages/averon-carel-lsp-int-live-v0.5.1.yaml
    refresh: 0s
```
Keep device name, API encryption, Wi-Fi and OTA settings. No second Modbus package/master. UART GPIO21 TX, GPIO20 RX (explicit pull-up disable), GPIO10 DE/RE. 19200 8N2, CAREL ID 1, LSP-INT ID 24. No active PC master connected simultaneously. Use appropriate isolated RS485 interfaces, common reference as required by hardware and correct termination at bus ends.

## Automatic polling and writes

One RTU transaction scheduler; one in-flight request. 13 existing CAREL groups and 16 LSP groups. Slave, function, length and CRC checked. FC05/06 echoes checked before separate FC01/03 readback. Separate communication counters and connectivity per slave. CAREL fast-status group and LSP identity group prioritized. LSP identity R123..125 must read 3122,19200,24; if absent only identity is probed, so CAREL can continue. LSP 350 ms response timeout; CAREL 200 ms; 50 ms inter-transaction gap. No automatic retries of writes or broadcast commands.

| LSP-INT address (zero-based) | FC | HA representation | Nominal poll |
|---|---|---|---|
| coils 0–3 | 01/05 | four triac command readbacks/switches | 1 s |
| coils 9–13 | 01 | five binary inputs, active low interpreted by slave | 1 s |
| R0–63 | 03 | 16 ROM strings (4 words per sensor) | 60 s |
| R64–79 | 03 | 16 raw temperatures and provisional estimates, 4 per request | 5 s |
| R80–81 | 03/06 | 2 AO setpoint sensors and writable numbers (raw 0–1000, 0–10 V) | 1 s |
| R82–83 | 03 | 2 AI raw ADC + estimated 0–10 V | 1 s |
| R84–98 | 03 | 5 high/low counter word pairs, 5 divider readbacks | 3 s |
| R86,89,92,95,98 | 06 | divider controls 1–10000 | on demand |
| R99–122 | 03 | 8 PCF address/direction/value triplets, raw diagnostics | 30 s |
| R123–125 | 03 | firmware, baud, slave identity | 3 s |
| R126 | 03 | MCU temperature raw | 30 s |

Nominal intervals are after completion and may be longer when bus is busy. No writes on boot. LSP output/divider changes no longer require manual arming. Each request is queued (up to 16 waiting, expires 15 s after submission), rechecks identity, reads the current raw value, skips FC05/06 if unchanged, and verifies a changed write by readback. Pending requests are discarded on identity loss. No automatic retries. CAREL manual arming and its existing guards remain unchanged. Switch state is EEPROM command state, not measured output. Check LSP-INT Nastawy triakow aktualne and LSP-INT Wejscia cyfrowe aktualne; switches and DI retain last known state if stale. No automatic repeated writes. PCF writes, reset counters, individual sensor removal and factory reset remain omitted. The new LSP-INT Reset wszystkich ROM czujnikow button sends FC05 coil 45 = 0xFF00 and verifies all 64 ROM words are 0xFFFF. Restart the physical LSP-INT module afterwards with all desired sensors connected: firmware v1.4.0 discovers sensors at startup; coil 45 only clears memory. Slot order may change. No full factory reset.

## Limitations and bench test

LSP v1.4.0 still restores output states from EEPROM and lacks a local communications watchdog. Disconnect mains loads and AO loads before flashing or testing, retain open CAREL STO and disconnected compressor. This is not a safety controller or autonomous heat pump yet. First check two connectivity entities, LSP firmware 3122/baud 19200/slave 24, counters and DI. Test AO1 setting 2.50 V (R80 raw 250) using suitable meter on the unloaded low-voltage output, then return to 0 V; verify both Modbus readback and actual voltage. For triacs, first validate command readback only, then use an appropriately protected test arrangement. Readback does not establish physical switching.

Temperature estimate is signed raw /8 based on a DallasTemperature version with getTemp() in 1/128 C; actual library version used by slave must be verified, 0xFFFF is treated as unavailable and can collide with negative temperature. AI estimate = ADC *10/1023, no calibration yet. Counter high word bug in LSP firmware remains; raw words intentionally shown separately. PCF values are diagnostic only. EEPROM output writes and 8-bit PWM limit suitability for frequent regulation. CAREL register map, existing parameter guards and no-RUN restriction retained, not newly validated.

Static checks only: 15 LSP set actions migrated, entity IDs unique and references resolved; original polling map and CAREL writes retained. ESPHome compile and on-hardware integration pending. No changes to LSP firmware in this release.
