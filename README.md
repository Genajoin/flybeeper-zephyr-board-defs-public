# FlyBeeper Zephyr board definitions

Open-source Zephyr RTOS board definitions for the [FlyBeeper](https://alpisto.eu/flybeeper) line of Bluetooth-LE wearables for paragliding pilots.

All boards target Nordic Semiconductor **nRF52832 (QFAA)** and integrate with mainline Zephyr (tested with NCS / Zephyr v3.5+).

Released under **Apache License 2.0** for community reference and contribution to the Nordic / paragliding hardware ecosystem.

---

## Board <-> device mapping

| Board | Product / role |
|---|---|
| `fbminibt` | **FlyBeeper mini BT** -- pocket-sized acoustic variometer with BLE (shipping product, see [alpisto.eu/flybeeper](https://alpisto.eu/flybeeper)) |
| `fbsv` | **FlyBeeper Solar Vario** -- supercapacitor + solar variometer, no battery |
| `fbtas` | **FlyBeeper TAS** -- autonomous true-airspeed sensor with pitot tube |
| `fbfanet` | **FlyBeeper FANET radio bridge** -- Bluetooth<->FANET (868 MHz LoRa) gateway |
| `fbfv` | **FlyBeeper FANET Vario combo** -- FANET radio + variometer single device |
| `fbv` | Legacy bare variometer (FbV revision line) |
| `fbf` | Legacy FANET-only device (FbF revision line) |
| `dk` | Internal **development board** for firmware bring-up -- full UART console + 6 hardware revisions |
| `flexturesh` | **Pogo-pin programming & test fixture** for production-line flashing and test (factory tool, not an end-user device) |

---

## Hardware overview

All boards share:

- **MCU**: Nordic nRF52832 QFAA (Cortex-M4, 512 KB flash, 64 KB RAM)
- **BLE**: Bluetooth LE 5.x via Zephyr controller (`CONFIG_BT_CTLR`)
- **Flash layout**: MCUboot + dual-slot OTA (image-0 / image-1) + storage partition
- **Toolchains**: `zephyr`, `gnuarmemb`, `xtools`

Per-board peripherals:

| Board | Sensors / radios |
|---|---|
| `fbminibt` | Goertek SPL06 pressure sensor (SPI), 4 GPIO buttons, PWM buzzer with 2-line volume control, RGB LED, battery monitor via SAADC |
| `fbsv` | SPL06 pressure (SPI), battery via lithium-ion charger IC |
| `fbtas` | SPL06 pressure, I2C device (pitot diff pressure), battery via lithium-ion charger IC, voltage divider |
| `fbfanet` | Semtech SX1262 LoRa radio (SPI), voltage divider |
| `fbfv` | SPL06 + SX1262 |
| `fbv`   | SPL06 + voltage divider |
| `fbf`   | (no external sensors) |
| `dk`    | SPL06 + SX1262, UART console |
| `flexturesh` | (no peripherals -- minimal stub for programming fixture) |

---

## Building

These board definitions plug into a standard Zephyr / NCS workspace:

```bash
# Copy or symlink boards/ into your Zephyr application tree, or
# add as a Zephyr module via west.yml

west build -b fbminibt@17 path/to/your/app
west build -b fbsv@4 path/to/your/app
# ... etc
```

Revisions per board (where applicable):

- `fbminibt` -- revisions 0, 17
- `fbsv` -- 0, 1, 4
- `fbtas` -- 4, 6, 7
- `fbfanet` -- 2, 3, 4, 9
- `fbfv` -- 1
- `fbv` -- 4
- `fbf` -- 1
- `dk` -- 1..6

---

## Scope of this repository

This repository contains **board definitions only**: device trees, pin control, Kconfig fragments, board runners. Application firmware (BLE services, sensor processing, UI logic) is **not** part of this release.

## License

Apache License 2.0 -- see [LICENSE](LICENSE).

Originally created from Nordic Semiconductor's board template (Apache-2.0), substantially modified by Alpisto d.o.o.

## Contact

- **Site**: [alpisto.eu](https://alpisto.eu)
- **Product showcase**: [alpisto.eu/flybeeper](https://alpisto.eu/flybeeper)
- **Email**: gena@alpisto.eu
