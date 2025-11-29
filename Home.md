# 🌟 HaloSense Wiki

> **Professional-grade presence detection for your smart home**

[![GitHub](https://img.shields.io/github/stars/Soriarty/HaloSense?style=social)](https://github.com/Soriarty/HaloSense)
[![License](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

## 📖 Welcome

HaloSense is an open-source smart home presence sensor combining mmWave radar, PIR motion, and ambient light sensing with multiple connectivity options (PoE, Ethernet+USB-C, WiFi+USB-C).

**This Wiki provides user-focused documentation. For technical/development docs, see the [docs/](https://github.com/Soriarty/HaloSense/tree/develop/docs) directory.**

---

## 🚀 Quick Navigation

### New to HaloSense?

- 👉 **[Getting Started Guide](Getting-Started)** - Start here!

### Ready to Build?

- 🔧 **[Assembly Guide](Assembly-Guide)** - Step-by-step instructions
- 🛒 **[Bill of Materials](Bill-of-Materials)** - What you need to buy
- 📦 **[Installation Guide](Installation-Guide)** - Setup and configuration

### Configure Your Device

- ⚙️ **[ESPHome Setup](ESPHome-Setup)** - Firmware configuration
- 🏠 **[Home Assistant Integration](Home-Assistant-Integration)** - Connect to HA
- 🎨 **[Configuration Examples](Configuration-Examples)** - Copy-paste configs

### Need Help?

- ❓ **[FAQ](FAQ)** - Frequently asked questions
- 🐛 **[Troubleshooting](Troubleshooting)** - Common issues and solutions
- 💬 **[Discussions](https://github.com/Soriarty/HaloSense/discussions)** - Ask the community

### For Developers

- 💻 **[Contributing](https://github.com/Soriarty/HaloSense/blob/develop/CONTRIBUTING.md)** - How to contribute
- 🔀 **[Git Flow](https://github.com/Soriarty/HaloSense/blob/develop/docs/development/git-flow.md)** - Development workflow
- 📚 **[Technical Docs](https://github.com/Soriarty/HaloSense/tree/develop/docs)** - Deep technical details

---

## ✨ Features

### 🎯 Multi-Sensor Detection
- **mmWave Radar** - Accurate presence detection (even stationary people)
- **PIR Motion** - Fast motion detection for instant room entry trigger
- **Ambient Light** - Lux measurement for smart lighting

**Why Both Sensors?**
- **PIR:** Instant (<0.1s) detection on room entry for immediate automations
- **mmWave:** Continuous monitoring, detects even stationary people
- **Combined:** Instant response + accurate presence tracking

### 🔌 Flexible Connectivity
- **PoE** - Single cable for power + data
- **Ethernet + USB-C** - Standard network with USB power
- **WiFi + USB-C** - Wireless connectivity

### 🏗️ Complete Design Package
- **Hardware** - KiCad PCB design (circular form factor)
- **Firmware** - ESPHome configuration
- **Enclosure** - 3D-printable housing

---

## 📊 Project Status

🚧 **Work in Progress** - Active development

**Completed:**
- ✅ Project structure and documentation
- ✅ Sensor selection and documentation (all 3 sensors)
  - ✅ mmWave radar: DFRobot C4001 (SEN0609)
  - ✅ PIR motion: Panasonic EKMC1604111
  - ✅ Ambient light: ROHM BH1750FVI
- ✅ Power budget analysis (1.3W typical, excellent PoE margin)
- ✅ IP rating specifications (IP54 target for kitchen/bathroom)
- ✅ Development workflow (Git Flow, Conventional Commits)
- ✅ Wiki structure and templates

**In Progress:**
- 🔨 Hardware design (KiCad PCB layout)
- 🔨 Firmware development (ESPHome)

**Planned:**
- 📋 Enclosure design (3D models)
- 📋 Prototyping and testing
- 📋 First stable release (v1.0.0)

---

## 🤝 Community

- **💬 [GitHub Discussions](https://github.com/Soriarty/HaloSense/discussions)** - Questions, ideas, showcase
- **🐛 [Issue Tracker](https://github.com/Soriarty/HaloSense/issues)** - Bug reports and feature requests
- **👥 [Contributors](https://github.com/Soriarty/HaloSense/graphs/contributors)** - Thank you!

---

## 📜 License

This project is licensed under **CC BY-NC-SA 4.0** for personal/DIY use.
Commercial use requires separate licensing. [Learn more →](https://github.com/Soriarty/HaloSense/blob/develop/LICENSE.md)

---

## 🔗 Quick Links

| Resource | Link |
|----------|------|
| 📦 Repository | https://github.com/Soriarty/HaloSense |
| 📖 Technical Docs | [/docs](https://github.com/Soriarty/HaloSense/tree/develop/docs) |
| 🚀 Getting Started | [Start Here](Getting-Started) |
| 🛠️ Contributing | [CONTRIBUTING.md](https://github.com/Soriarty/HaloSense/blob/develop/CONTRIBUTING.md) |
| 💬 Discussions | [GitHub Discussions](https://github.com/Soriarty/HaloSense/discussions) |
| 📄 License | [LICENSE.md](https://github.com/Soriarty/HaloSense/blob/develop/LICENSE.md) |

---

**Maintained by:** [@Soriarty](https://github.com/Soriarty)
**Last Updated:** 2025-11-29

---

_Star ⭐ the repository if you find this project useful!_
