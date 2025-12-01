# Getting Started with HaloSense

Welcome to HaloSense! This guide will help you get started with building and using your HaloSense presence sensor.

## 🚧 Quick Overview

HaloSense is an open-source smart home presence sensor that combines:
- **mmWave Radar** (DFRobot C4001) for accurate presence detection
- **PIR Motion Sensor** for traditional motion backup
- **Ambient Light Sensor** for smart lighting automation
- **Flexible connectivity** via PoE, Ethernet+USB-C, or WiFi+USB-C

---

## 📋 What You'll Need

### Hardware
1. **[Bill of Materials](Bill-of-Materials)** - Complete parts list
2. **Soldering equipment** - Iron, solder, flux, etc.
3. **3D printer** - Or access to printing service
4. **Computer** - For programming firmware

### Software
1. **[ESPHome](https://esphome.io/)** - Firmware framework
2. **[Home Assistant](https://www.home-assistant.io/)** (optional) - For automation
3. **[KiCad](https://www.kicad.org/)** (optional) - If modifying hardware

---

## 🛠️ Build Process

### Step 1: Order Components
Follow the **[Bill of Materials](Bill-of-Materials)** to order all required parts.

**Key components:**
- PCB (order from manufacturer using Gerber files)
- DFRobot C4001 mmWave sensor
- ESP32-POE components
- Panasonic EKMC1604111 PIR sensor
- ROHM BH1750FVI light sensor

### Step 2: Assemble Hardware
Follow the **[Assembly Guide](Assembly-Guide)** for step-by-step instructions.

**Estimated time:** 2-4 hours (first build)

### Step 3: Flash Firmware
Configure and flash ESPHome firmware. See **[ESPHome Setup](ESPHome-Setup)**.

### Step 4: Install Device
Mount and configure your HaloSense. See **[Installation Guide](Installation-Guide)**.

---

## 🏠 Home Assistant Integration

Once your device is running, integrate with Home Assistant:

1. **Auto-discovery:** Home Assistant should automatically discover your device
2. **Manual:** Add via ESPHome integration
3. **Configure:** Set up automations and dashboard cards

See **[Home Assistant Integration](Home-Assistant-Integration)** for details.

---

## ❓ Need Help?

- **[FAQ](FAQ)** - Common questions
- **[Troubleshooting](Troubleshooting)** - Common issues
- **[Discussions](https://github.com/Soriarty/HaloSense/discussions)** - Ask the community
- **[Issues](https://github.com/Soriarty/HaloSense/issues)** - Report bugs

---

## 🚧 Project Status

**Current Phase:** Phase 1 Complete ✅ | Phase 2 Starting Soon

**Phase 1 - Component Selection & Planning (100% Complete):**
- ✅ All sensors selected and fully documented
  - ✅ mmWave: DFRobot C4001 (UART, GPIO16/GPIO9)
  - ✅ PIR: Panasonic EKMC1604111 (Digital, GPI35)
  - ✅ Light: ROHM BH1750FVI (I2C, GPIO32/GPIO33)
- ✅ ESP32-WROOM-32E selected (all GPIOs available)
- ✅ Hardware components documented (Ethernet PHY, PoE, Power ICs)
- ✅ GPIO allocation finalized (no conflicts)
- ✅ Power budget analysis complete
- ✅ Development workflow established

**Next Phase:** Hardware Design (Schematic, PCB, BOM) - Target 2026 Q3

**Follow development:** [GitHub Repository](https://github.com/Soriarty/HaloSense)

---

## 🤝 Contributing

Want to help? See **[Contributing Guide](https://github.com/Soriarty/HaloSense/blob/develop/CONTRIBUTING.md)**.

---

**Next:** [Bill of Materials](Bill-of-Materials) →
