# Hackintosh — Dell Precision 5520 → MacBook Pro 16,4

![Desktop Preview](https://github.com/GUNNERSx/Dell-Precision5520-hackintosh/blob/main/Tahoe.webp)

---

## 🛠️ Specifications

![Specs](https://github.com/GUNNERSx/Dell-Precision5520-hackintosh/blob/main/specs.webp)

---

## 🔄 Bootloader & Triple Boot

- **OpenCore:** `1.0.8` [Releases](https://github.com/acidanthera/OpenCorePkg/releases)
- **rEFInd:** [Official Website](https://www.rodsbooks.com/refind/)

![rEFInd Boot Manager](https://github.com/GUNNERSx/Dell-Precision5520-hackintosh/blob/main/VENTURA%20OC%201.05/reFindBootManager.webp)

### 💻 Triple Boot Setup
- 🍎 **macOS:** Tahoe `26.7.xx`
- 🐧 **Linux:** Linux Mint `22`
- 🪟 **Windows:** Windows `11`

---

## ⚙️ Configuration

| Composant | Détails | Composant | Détails |
| :--- | :--- | :--- | :--- |
|  **SMBIOS** | MacBook Pro 2019 (`16,4`) |  **macOS** | Tahoe `26.7.xx` |
| 🧠 **Processeur** | Intel Core i7-7820HQ (Kaby Lake-H, 4 cœurs) | 🎨 **iGPU** | Intel HD Graphics 630 (`8086-591B`) |
| 🧵 **Mémoire** | 16GB x2 | 🎮 **dGPU** | NVIDIA Quadro M1200 (`10DE-13B6`, Maxwell) |
| 🖥️ **Carte mère** | Dell Precision 5520 (Chipset `CM238`) | 💾 **Stockage** | Samsung SSD 970 EVO 500GB (`144D-A808`) |
| 🧬 **BIOS** | `1.40.0` (UEFI, Secure Boot désactivé) | 📺 **Écran** | `SHP1453` — `1920x1080` (Interne, HD 630) |
| 🌐 **Wi-Fi** | Intel Dual Band Wireless-AC 8265 (`8086-24FD`) | 📡 **Bluetooth** | Intel Wireless Bluetooth (`8087-0A2B`) |
| 🔊 **Audio** | Realtek (Layout `16`) / Intel HDMI (`8086-280B`) | 💳 **Lecteur SD** | Realtek PCIe CardReader (`10EC-525A`) |

---

## ✅ Working Components

| Component | Status & Notes |
| :--- | :--- |
| 🎮 **GPU** | Intel UHD Graphics 630 — Fully functional |
| 📶 **Wi-Fi** | Intel AC 8265 via `ForbiddenItlwm` — Native support |
| 📡 **Bluetooth** | [IntelBluetoothFirmware](https://github.com/lshbluesky/IntelBluetoothFirmware) — Stable |
| 🔊 **Audio** | Speakers & Microphone — Working properly |
| 🖱️ **Input Devices** | Keyboard & Mouse — Responsive |
| 🔌 **USB Ports** | All ports mapped and functioning ([USBToolBox](https://github.com/USBToolBox/tool)) |
| 🌙 **Sleep / Wake** | Works reliably |
| 🔆 **Brightness Keys** | Brightness controls work as expected |
| 🛞 **Trackpad** | Lag fixed — Smooth operation |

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
```[cite: 1, 2]