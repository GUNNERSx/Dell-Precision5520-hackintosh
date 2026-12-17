# Hackintosh — Dell Precision 5520 → MacBook Pro 16,4

![Desktop Preview](https://github.com/GUNNERSx/Dell-Precision5520-hackintosh/blob/main/Tahoe.webp)

---

## 🛠️ Specifications

![Specs](https://github.com/GUNNERSx/Dell-Precision5520-hackintosh/blob/main/specs.webp)

---

## 🔄 Bootloader & Triple Boot

- **OpenCore:** `1.0.8` — [Releases](https://github.com/acidanthera/OpenCorePkg/releases)
- **rEFInd:** [Official Website](https://www.rodsbooks.com/refind/)

![rEFInd Boot Manager](https://github.com/GUNNERSx/Dell-Precision5520-hackintosh/blob/main/VENTURA%20OC%201.05/reFindBootManager.webp)

### 💻 Triple Boot Setup
- 🍎 **macOS:** Tahoe `26.7.xx`
- 🐧 **Linux:** Linux Mint `22`
- 🪟 **Windows:** Windows `11`

---

## ⚙️ Configuration

| Component | Details | Component | Details |
| :--- | :--- | :--- | :--- |
| 💻 **SMBIOS Model** | MacBook Pro 2019 (16,4) | 🧩 **macOS Version** | Tahoe `26.7.xx` |
| 🧠 **Processor** | Intel Core i7-7820HQ | 🎨 **Graphics** | Intel UHD 630 |
| 🧵 **Memory** | 16GB x2 | 💾 **Storage** | Samsung SSD 970 EVO |
| 🖥️ **Motherboard** | Dell | 🧬 **BIOS Revision** | Dell BIOS |
| 🌐 **Network** | Intel AC 8265 | 🔊 **Audio** | Realtek (Layout `42`) |
| 📺 **Display** | Dell LCD | 🖼️ **Monitor** | Integrated LCD |

---

## ✅ Working Components

| Component | Status & Notes |
| :--- | :--- |
| 🎮 **GPU** | Intel UHD Graphics 630 — Fully functional ✅ |
| 📶 **Wi-Fi** | Intel AC 8265 via `ForbiddenItlwm` — Native support ✅ |
| 📡 **Bluetooth** | [IntelBluetoothFirmware](https://github.com/lshbluesky/IntelBluetoothFirmware) — Stable ✅ |
| 🔊 **Audio** | Speakers & Microphone — Working properly ✅ |
| 🖱️ **Input Devices** | Keyboard & Mouse — Responsive ✅ |
| 🔌 **USB Ports** | All ports mapped and functioning ✅ ([USBToolBox](https://github.com/USBToolBox/tool)) |
| 🌙 **Sleep / Wake** | Works reliably ✅ |
| 🔆 **Brightness Keys** | Brightness controls work as expected ✅ |
| 🛞 **Trackpad** | Lag fixed — Smooth operation ✅ |

---

## 🧱 Post-Installation

> ⚠️ **Important:** This EFI uses a placeholder/random Platform ID. Make sure to generate your own unique SMBIOS values before daily use.

Recommended tools:
- 🔧 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS)
- 🧰 [OCAT – OpenCore Auxiliary Tool](https://github.com/ic005k/OCAuxiliaryTools/releases)

---

## 🙏 Credits

- 💡 [Dortania Team](https://dortania.github.io/OpenCore-Install-Guide/prerequisites.html#prerequisites) — OpenCore Install Guide & documentation
- 🔧 [Acidanthera / OpenCore Team](https://github.com/acidanthera/OpenCorePkg) — Bootloader and core kexts

---

*Feel free to fork, contribute, or open an issue on GitHub. This repository is shared to help Hackintosh users get the most out of their Dell Precision 5520.*