# AVERON Heat Pump Controller

Autonomous water-to-water heat pump controller based on ESPHome.

## Hardware

- KAMAMI Labs KAmod ESP32-C3 DIN (7–32 V DC or USB-C 5 V)
- CAREL Power+ PSD0022400 via Modbus RTU (planned)
- Future I²C expansion for temperature, pressure, flow and actuator interfaces
- Well-water circulation circuit, extraction and discharge wells
- EEV and circulation pump control (planned)

Hardware reference: https://wiki.kamamilabs.com/index.php?title=KAmod_ESP32-C3_DIN_(PL)

## Commissioning firmware v0.1.0

Keep the ESPHome Device Builder generated local configuration, including its device name, API encryption, OTA and Wi-Fi credentials. Append:

```yaml
packages:
  averon_heatpump:
    url: https://github.com/averonoffgrid/averon-heatpump-esp32
    ref: main
    files:
      - packages/kamod-esp32-c3-din-v0.1.0.yaml
    refresh: 0s
```

The versioned package path is intended to remain stable. Upgrade to a new version by explicitly changing the path. Review changes before installing. No secrets belong in this public repository.

Package features: Wi-Fi/API diagnostics, I²C bus scan, RS485 UART initialization, four internal MOSFET outputs initialized off. Serial settings 19200 8N2 are provisional. No Modbus transactions or compressor control yet. The package is not compiled or hardware-tested yet.

## KAmod RS485 RX workaround — 2026-12-16

The original read-only CAREL scanner transmitted valid requests, but its local UART received zero bytes (94 requests; 94 valid responses on an independent USB monitor). In scanner v0.1.4-test-a, explicitly disabling the GPIO20 internal pull-up after UART initialization and after `load_settings(false)` restored reception. ESPHome 2026.10.1, ESP-IDF, ESP32-C3, 19200 8N2, slave 1. The log shows 176 validated local responses and 1234 received bytes at the last completed cycle, with 177th request pending at log end. Hardware ID 4022. This is a demonstrated workaround, not a confirmed electrical root cause. No circuit modifications were made.

```cpp
gpio_pullup_dis(GPIO_NUM_20);
```

Source reference: [Kamami reference firmware, pro_rsbus.cpp](https://github.com/KAMAMI-Labs/KAmod-ESP32-C3-DIN/blob/main/src/pro_rsbus.cpp). The function is called after UART configuration. Reapply after future UART reconfiguration.

| Package | Purpose | Validation |
| --- | --- | --- |
| [scanner v0.1.4-test-a](packages/carel-psd0-modbus-scanner-v0.1.4-test-a.yaml) | Read-only register 149 / repeated address | Hardware RX success |
| [full read v0.3.2](packages/carel-psd0-full-read-v0.3.2.yaml) | Standalone snapshot of the existing 92-register map, FC03/FC04 | Source checked; compile and bench test pending |
| [PM setup v0.3.3](packages/carel-psd0-pm-setup-v0.3.3.yaml) | Standalone snapshot and guarded single-register FC06 | Source checked; compile and bench test pending; no RUN/autotuning |
| [KAmod base v0.1.2](packages/kamod-esp32-c3-din-v0.1.2.yaml) + [CAREL read-only module v0.2.0-test.2](packages/carel-psd0-v0.2.0-test.2.yaml) | Periodic native Modbus polling | Source checked; compile and bench test pending |

Use only one standalone package, or the indicated base/module pair. Preserve local name, API key, OTA and Wi-Fi settings. No credentials in this repository. For comparison of two inverters use the read-only v0.3.2 package, compressor disconnected and STO inhibited. For a successful single-register FC03 snapshot expect 92 TX, 92 valid responses, 644 RX bytes and zero exceptions. The existing register descriptions/scales and PM parameter limits have not been independently revalidated in this change; do not write motor parameters until the manufacturer profile and safe commissioning conditions are confirmed.

## Continuous controller v0.4.0

Use standalone [carel-psd0-live-v0.4.0.yaml](packages/carel-psd0-live-v0.4.0.yaml) in the local ESPHome packages list instead of the earlier scanner/snapshot/PM package. Automatic periodic FC03, 92 register sensors, 49 non-optimistic parameter numbers, STOP and alarm reset buttons. See the [complete register map and restrictions](docs/carel-psd0-modbus-map-v0.4.0.md). Guarded bench-only writes, no automatic writes at boot and no RUN or autotuning. Source checked, compile and bench validation pending.

## Safety

Bench commissioning only. Disconnect the inverter and all output loads. Software output initialization is not a hardware safety interlock. Independent pressure, temperature and electrical protection and appropriate STO wiring are required before operating a compressor. Verify RS485 electrical isolation and communication settings.

## Roadmap

- v0.2: documented CAREL register reads and unit conversions, no writes
- v0.3: temperature, pressure and flow measurement
- Later: controlled writes, circulation pump, EEV and local safety/state machine
- Autonomous heat pump operation only after system validation

No software license has been selected yet.

## CAREL + LSP-INT v0.5.0

Standalone [shared-bus package](packages/averon-carel-lsp-int-live-v0.5.0.yaml) retains CAREL v0.4.0 telemetry and adds LSP-INT v1.4.0 (slave 24) automatic I/O, DS18B20 and diagnostic reads with guarded FC05/06 writes. [Installation and bench-test instructions](docs/averon-carel-lsp-int-v0.5.0.md). Static source verification only; compile and hardware validation pending. Keep loads disconnected; no autonomous control or hardware fail-safe yet.

## CAREL + LSP-INT v0.5.2

[ESPHome package](packages/averon-carel-lsp-int-live-v0.5.2.yaml) and [documentation](docs/averon-carel-lsp-int-v0.5.2.md). Compatible with FW 3122 and 3123. MCU temperature in °C, explicit DS scaling and full 32-bit counters with FW 3123; preserves raw diagnostics. Install ESP32 first. Static checks only; compilation and bench validation pending.
