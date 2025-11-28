# Troubleshooting Guide

Common issues and solutions for HaloSense.

---

## 🔍 Quick Diagnostics

Before diving into specific issues:

1. **Check power:** LED should be lit
2. **Check network:** Device should be pingable
3. **Check logs:** ESPHome logs show detailed info
4. **Check connections:** Verify all cables secure

---

## Power Issues

### Device Won't Power On

**Symptoms:** No LED, no response

**Checklist:**
- [ ] Power adapter connected and working (5V/2A minimum)
- [ ] USB-C cable supports data (not charge-only)
- [ ] PoE injector/switch working (if using PoE)
- [ ] Check voltage at power input (should be 5V)
- [ ] Inspect for shorts or damaged components

**Solutions:**
1. Try different power adapter
2. Try different USB-C cable
3. Test PoE port with known-good device
4. Measure voltage with multimeter
5. Check for reversed polarity

### Power LED Flashing

**Symptoms:** LED blinks/flashes repeatedly

**Possible causes:**
- Insufficient power supply
- Firmware boot loop
- Hardware fault

**Solutions:**
1. Use 2A (or higher) power adapter
2. Check ESPHome logs for crash reason
3. Re-flash firmware via USB
4. Inspect for solder bridges

---

## Network Issues

### Device Won't Connect to WiFi

**Symptoms:** No WiFi connection, can't access web interface

**Checklist:**
- [ ] SSID and password correct in config
- [ ] Using 2.4GHz WiFi (ESP32 doesn't support 5GHz)
- [ ] WiFi signal strong enough
- [ ] Router not blocking new devices
- [ ] mDNS enabled on network

**Solutions:**
1. Double-check WiFi credentials
2. Move closer to router for testing
3. Enable fallback AP mode in ESPHome config
4. Check router DHCP leases
5. Try manual IP configuration

### Ethernet Not Working

**Symptoms:** No connection via Ethernet cable

**Checklist:**
- [ ] Ethernet cable working (test with other device)
- [ ] RJ45 connector properly soldered
- [ ] LAN8720 PHY chip configured correctly
- [ ] Switch/router port working
- [ ] Link LED on RJ45 jack lit

**Solutions:**
1. Test cable with cable tester
2. Try different Ethernet port on switch
3. Check ESPHome Ethernet configuration
4. Inspect solder joints on RJ45 connector
5. Verify PHY chip orientation and connections

### Can't Access Web Interface

**Symptoms:** Device connected but web interface unreachable

**Checklist:**
- [ ] Device IP address known
- [ ] Same network/subnet as computer
- [ ] Firewall not blocking port 80
- [ ] mDNS working (can ping hostname.local)

**Solutions:**
1. Find IP via router DHCP table
2. Use IP address instead of hostname
3. Disable firewall temporarily for testing
4. Check ESPHome logs for boot errors

---

## Sensor Issues

### mmWave Sensor Not Detecting

**Symptoms:** No presence detection, sensor offline

**Checklist:**
- [ ] Sensor powered (5V)
- [ ] UART TX/RX connected correctly (TX→RX, RX→TX)
- [ ] Baud rate 115200 in config
- [ ] Sensor not obstructed
- [ ] ESPHome detects sensor on boot

**Solutions:**
1. Swap TX/RX pins if reversed
2. Verify baud rate in firmware: `baud_rate: 115200`
3. Test sensor with serial monitor
4. Check sensor power LED
5. Ensure no metal/obstacles in front

**Testing with serial monitor:**
```bash
esphome logs halosense.yaml
# Look for UART communication from C4001
```

### PIR Sensor False Triggers

**Symptoms:** Motion detected when no movement

**Possible causes:**
- Sensitivity too high
- Air currents (HVAC)
- Temperature changes
- Sunlight/heat sources
- Electrical interference

**Solutions:**
1. Adjust PIR sensitivity (potentiometer or firmware)
2. Shield from air vents
3. Block direct sunlight
4. Add firmware delay/debounce
5. Filter triggers in Home Assistant

### Light Sensor Erratic Readings

**Symptoms:** Lux values jumping wildly or incorrect

**Checklist:**
- [ ] I2C connections correct (SDA/SCL)
- [ ] Pull-up resistors present (if external sensor)
- [ ] Sensor not damaged
- [ ] Calibration values correct

**Solutions:**
1. Run `i2c_scan` in ESPHome to detect sensor
2. Check I2C bus for conflicts
3. Calibrate sensor against known light source
4. Add averaging filter in firmware
5. Check sensor datasheet for I2C address

---

## Firmware Issues

### Can't Flash Firmware

**Symptoms:** Upload fails, device not recognized

**Checklist:**
- [ ] USB drivers installed (CP2102/CH340)
- [ ] USB cable supports data
- [ ] Correct COM port selected
- [ ] Device in bootloader mode (if needed)
- [ ] ESPHome compilation successful

**Solutions:**
1. Install CH340/CP2102 drivers
2. Try different USB cable (must be data cable)
3. Try different USB port
4. Hold BOOT button while connecting (if available)
5. Check ESPHome compile logs for errors

### OTA Updates Failing

**Symptoms:** Over-The-Air update doesn't complete

**Possible causes:**
- Weak WiFi signal
- Not enough free flash space
- Firmware too large
- OTA password mismatch

**Solutions:**
1. Move device closer to WiFi for update
2. Remove unnecessary components from config
3. Enable minimal build for update
4. Check OTA password in config
5. Use USB upload instead

### Device Rebooting Randomly

**Symptoms:** Frequent restarts, disconnections

**Checklist:**
- [ ] Power supply adequate (2A minimum)
- [ ] No voltage drops under load
- [ ] No watchdog timeouts in logs
- [ ] No memory leaks
- [ ] Firmware stable version

**Solutions:**
1. Upgrade to higher-amp power supply
2. Check ESPHome logs for crash reason
3. Disable WiFi sleep mode
4. Reduce sensor polling frequency
5. Update to latest ESPHome stable

---

## Home Assistant Issues

### Device Not Auto-Discovered

**Symptoms:** Home Assistant doesn't find device

**Checklist:**
- [ ] Device on same network as HA
- [ ] mDNS enabled on network
- [ ] ESPHome API enabled in config
- [ ] API password/key matches
- [ ] Firewall not blocking port 6053

**Solutions:**
1. Manually add via ESPHome integration
2. Use IP address instead of hostname
3. Check HA logs for discovery errors
4. Restart Home Assistant
5. Re-flash device with correct API settings

### Sensors Not Updating

**Symptoms:** Sensor values stuck, not changing

**Checklist:**
- [ ] Device online and connected
- [ ] Update interval not too long
- [ ] Filters not blocking updates
- [ ] Home Assistant recorder working

**Solutions:**
1. Check ESPHome logs for sensor readings
2. Reduce update_interval in config
3. Remove aggressive filters
4. Restart Home Assistant
5. Check database for write errors

---

## Hardware Issues

### Excessive Heat

**Symptoms:** Device hot to touch (>60°C)

**Possible causes:**
- Short circuit
- High current draw
- Poor ventilation
- Voltage regulator overload

**Solutions:**
1. **DISCONNECT POWER IMMEDIATELY**
2. Inspect for shorts with multimeter
3. Check current draw (should be <1A)
4. Improve enclosure ventilation
5. Verify all component values correct

### Intermittent Connectivity

**Symptoms:** Device connects/disconnects randomly

**Possible causes:**
- Weak WiFi signal
- Faulty Ethernet cable
- Bad solder joints
- Power instability
- Antenna issues

**Solutions:**
1. Check signal strength (RSSI in logs)
2. Replace Ethernet cable
3. Reflow solder joints
4. Use better power supply
5. Improve WiFi antenna placement

---

## Advanced Diagnostics

### Checking Logs

**Real-time logging:**
```bash
esphome logs halosense.yaml
```

**Look for:**
- Boot messages
- Sensor initialization
- Network connection
- Error messages
- Crash dumps

### I2C Bus Scan

**Find connected I2C devices:**

Add to ESPHome config:
```yaml
i2c:
  sda: GPIO_SDA
  scl: GPIO_SCL
  scan: true
```

### Serial Monitor Test

**Test UART sensors directly:**

```bash
# Connect to serial port
screen /dev/ttyUSB0 115200
# or
minicom -D /dev/ttyUSB0 -b 115200
```

### Voltage Testing

**Measure with multimeter:**
- 5V rail (should be 4.8-5.2V)
- 3.3V rail (should be 3.2-3.4V)
- Sensor power (check datasheet)

### Network Diagnostics

**Ping test:**
```bash
ping halosense.local
# or
ping 192.168.1.xxx
```

**Port scan:**
```bash
nmap -p 80,6053 halosense.local
```

---

## Getting Help

### Before Asking for Help

Gather this information:
1. Hardware revision
2. Firmware version (ESPHome)
3. Power mode (PoE/USB-C/WiFi)
4. Sensors installed
5. Error logs
6. Photos of assembly (if hardware issue)

### Where to Ask

- **[GitHub Discussions](https://github.com/Soriarty/HaloSense/discussions)** - Community help
- **[GitHub Issues](https://github.com/Soriarty/HaloSense/issues)** - Bug reports
- **[ESPHome Discord](https://discord.gg/KhAMKrd)** - ESPHome-specific help

---

## Emergency Recovery

### Factory Reset

**If device completely unresponsive:**

1. Connect via USB-C
2. Erase flash:
   ```bash
   esptool.py --port /dev/ttyUSB0 erase_flash
   ```
3. Re-flash firmware from scratch
4. Reconfigure from backup

### Bootloader Recovery

**If bootloader corrupted:**

1. Enter download mode (hold BOOT + reset)
2. Flash bootloader using esptool
3. Flash firmware
4. Test functionality

---

## Prevention Tips

**Avoid future issues:**

✅ **Do:**
- Use quality power supplies
- Test components before assembly
- Keep firmware updated
- Monitor logs regularly
- Maintain good WiFi signal
- Use ESD protection

❌ **Don't:**
- Use cheap/fake USB cables
- Exceed voltage ratings
- Block sensor line of sight
- Modify firmware without testing
- Expose to moisture/heat
- Skip safety checks

---

**Still having issues?** Ask in [Discussions](https://github.com/Soriarty/HaloSense/discussions) or [open an issue](https://github.com/Soriarty/HaloSense/issues).

---

**Last Updated:** 2025-11-28
