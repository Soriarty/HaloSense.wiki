# Frequently Asked Questions (FAQ)

Common questions about HaloSense.

---

## General Questions

### What is HaloSense?

HaloSense is an open-source smart home presence sensor combining mmWave radar, PIR motion, and ambient light detection with PoE/Ethernet/WiFi connectivity. It's designed for reliable, wired presence detection in home automation systems.

### Why use HaloSense instead of commercial sensors like Aqara FP2?

**Advantages:**
- ✅ **Wired networking** - PoE or Ethernet for rock-solid reliability
- ✅ **Open source** - Full control, no cloud dependencies
- ✅ **ESPHome** - Seamless Home Assistant integration
- ✅ **Customizable** - Modify hardware/firmware to your needs
- ✅ **Privacy** - All processing happens locally

### Is HaloSense ready to build?

⚠️ **Not yet.** The project is in active development:
- ✅ All sensors selected and documented
- ✅ Power budget analysis complete
- 🔨 Hardware design in progress
- 🔨 Firmware development in progress
- 📋 Enclosure design planned

Follow development on [GitHub](https://github.com/Soriarty/HaloSense).

---

## Hardware Questions

### What sensors does HaloSense use?

**Selected sensors:**
- **mmWave:** DFRobot C4001 (SEN0609) - 24GHz FMCW radar
- **PIR:** Panasonic EKMC1604111 - Wall installation type, <0.1s response
- **Light:** ROHM BH1750FVI - I2C ambient light sensor, 1-65,535 lx

### Can I use different sensors?

Yes! The design is modular. You can substitute compatible sensors, but you'll need to adjust the firmware configuration accordingly.

### Does it require PoE or can I use USB-C?

**Multiple power options:**
- PoE (IEEE 802.3af) - Single cable for power + data
- Ethernet + USB-C - Network via Ethernet, power via USB
- WiFi + USB-C - Wireless connectivity with USB power

### What PCB manufacturer should I use?

Any PCB manufacturer that accepts Gerber files works:
- JLCPCB
- PCBWay
- OSH Park
- Aisler

Typical cost: $5-20 for 5 boards (excluding shipping).

---

## Firmware Questions

### What firmware does it use?

**ESPHome** - A popular firmware framework for ESP32/ESP8266 that integrates seamlessly with Home Assistant.

### Do I need Home Assistant?

No, but it's recommended. ESPHome can work standalone or with other platforms that support MQTT/APIs.

### Can I use WiFi instead of Ethernet?

Yes! The ESP32 supports both:
- **Ethernet** (preferred for reliability)
- **WiFi** 2.4GHz (fallback or primary if you prefer)

### How do I update firmware?

**Two methods:**
1. **OTA (Over-The-Air)** - Update wirelessly via ESPHome
2. **USB-C** - Connect directly to computer

---

## Assembly Questions

### What tools do I need?

**Essential:**
- Soldering iron and solder
- Flush cutters
- Screwdriver
- Multimeter
- USB-C cable

**Recommended:**
- 3D printer (or printing service)
- ESD mat and wrist strap
- Helping hands/magnifier

See [Assembly Guide](Assembly-Guide) for complete list.

### How difficult is assembly?

**Skill level:** Intermediate

**Required skills:**
- Basic soldering (through-hole and SMD)
- Electronics familiarity
- 3D printer operation (optional)

**Time:** 2-4 hours for first build

### Can I order pre-assembled boards?

Not currently, but you could:
- Use PCB assembly service (extra cost)
- Assemble yourself following the guide
- Find local maker space for help

---

## Configuration Questions

### How do I configure the sensors?

Via **ESPHome YAML configuration**. See:
- [ESPHome Setup](ESPHome-Setup)
- [Configuration Examples](Configuration-Examples)

### What's the detection range?

**DFRobot C4001 mmWave:**
- Presence detection: up to 16m
- Motion detection: up to 25m
- Beam angle: 100° × 40°

**PIR:** Three-step lens (12m / 6m / 3m detection zones), 105° horizontal coverage

### Can I adjust sensitivity?

Yes! All sensors can be calibrated via ESPHome configuration:
- mmWave radar sensitivity
- PIR trigger threshold
- Light sensor calibration

---

## Integration Questions

### How do I add to Home Assistant?

**Auto-discovery:**
1. Flash ESPHome firmware
2. Connect device to network
3. Home Assistant automatically discovers it
4. Click "Configure" in notifications

**Manual:**
1. Go to Settings → Integrations
2. Add "ESPHome"
3. Enter device IP address

### Does it work with other platforms?

ESPHome supports:
- **Home Assistant** (native integration)
- **MQTT** (for other platforms)
- **HTTP API** (for custom integrations)

### Can I use multiple HaloSense devices?

Yes! Each device gets a unique hostname and can be added separately to Home Assistant.

---

## Troubleshooting Questions

### Device won't connect to WiFi

**Check:**
- SSID and password correct
- 2.4GHz WiFi (ESP32 doesn't support 5GHz)
- WiFi signal strength
- Try fallback AP mode

See [Troubleshooting](Troubleshooting) for details.

### mmWave sensor not detecting

**Check:**
- UART pins correct (TX/RX)
- Baud rate 115200
- 5V power to sensor
- No obstructions in front of sensor

See [Troubleshooting](Troubleshooting) for details.

### Power consumption higher than expected

**Typical consumption:**
- PoE mode: ~5W
- USB-C mode: ~3W

**High consumption causes:**
- WiFi enabled (adds ~1W)
- LED brightness high
- Multiple sensors active

---

## Licensing Questions

### Can I build HaloSense for personal use?

**Yes!** The project is licensed under CC BY-NC-SA 4.0 for personal/DIY use.

### Can I sell HaloSense devices?

**No** (not under the CC BY-NC-SA 4.0 license). Commercial use requires a separate licensing agreement. Contact [@Soriarty](https://github.com/Soriarty) for inquiries.

### Can I modify the design?

**Yes!** You can:
- ✅ Modify for personal use
- ✅ Share modifications (under same license)
- ✅ Use in your own projects (non-commercial)

### Can I use HaloSense in a commercial product?

Contact [@Soriarty](https://github.com/Soriarty) for commercial licensing.

---

## Contributing Questions

### How can I help?

Many ways to contribute:
- Test and report bugs
- Improve documentation
- Share your build photos
- Suggest component alternatives
- Submit hardware/firmware improvements

See [Contributing Guide](https://github.com/Soriarty/HaloSense/blob/develop/CONTRIBUTING.md).

### I found a bug, what should I do?

1. Check [existing issues](https://github.com/Soriarty/HaloSense/issues)
2. If new, [create an issue](https://github.com/Soriarty/HaloSense/issues/new)
3. Include detailed information (hardware, firmware, logs)

### Can I request features?

Yes! [Open a feature request](https://github.com/Soriarty/HaloSense/issues/new) or start a [Discussion](https://github.com/Soriarty/HaloSense/discussions).

---

## Still Have Questions?

- **[Troubleshooting](Troubleshooting)** - Common issues and solutions
- **[Discussions](https://github.com/Soriarty/HaloSense/discussions)** - Ask the community
- **[Issues](https://github.com/Soriarty/HaloSense/issues)** - Report bugs or request features

---

**Last Updated:** 2025-11-28
