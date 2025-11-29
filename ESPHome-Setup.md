# ESPHome Setup

Guide for configuring and flashing ESPHome firmware on HaloSense.

## 🚧 Work in Progress

Detailed ESPHome configuration guide will be completed as firmware development progresses.

---

## Quick Start

### Install ESPHome

```bash
pip install esphome
```

### Flash Firmware

1. Connect device via USB-C
2. Compile and upload:
   ```bash
   esphome run halosense.yaml
   ```

---

## Configuration

See [firmware/](https://github.com/Soriarty/HaloSense/tree/develop/firmware) for configuration templates.

**Key sensors:**
- DFRobot C4001 mmWave (UART, 115200 baud)
- Panasonic EKMC1604111 PIR (digital GPIO)
- ROHM BH1750FVI light (I2C, 0x23 or 0x5C)

---

**Last Updated:** 2025-11-29
