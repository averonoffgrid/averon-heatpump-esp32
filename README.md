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

## Safety

Bench commissioning only. Disconnect the inverter and all output loads. Software output initialization is not a hardware safety interlock. Independent pressure, temperature and electrical protection and appropriate STO wiring are required before operating a compressor. Verify RS485 electrical isolation and communication settings.

## Roadmap

- v0.2: documented CAREL register reads and unit conversions, no writes
- v0.3: temperature, pressure and flow measurement
- Later: controlled writes, circulation pump, EEV and local safety/state machine
- Autonomous heat pump operation only after system validation

No software license has been selected yet.
