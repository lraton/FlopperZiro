<div align="center">

  <img src="img/logo.png" alt="FlopperZiro Logo" width="140" height="140">

  # FlopperZiro
  
  **An open-source, DIY, cost-effective multi-tool inspired by the Flipper Zero.**  
  *“An orribol copi of FlipperZero, uit worst inglish”*

  <p align="center">
    <img alt="Github top language" src="https://img.shields.io/github/languages/top/lraton/FlopperZiro?style=for-the-badge&color=56BEB8">
    <img alt="Repository size" src="https://img.shields.io/github/repo-size/lraton/FlopperZiro?style=for-the-badge&color=56BEB8">
    <img alt="License" src="https://img.shields.io/github/license/lraton/FlopperZiro?style=for-the-badge&color=56BEB8">
    <img alt="Github issues" src="https://img.shields.io/github/issues/lraton/FlopperZiro?style=for-the-badge&color=56BEB8">
    <img alt="Github forks" src="https://img.shields.io/github/forks/lraton/FlopperZiro?style=for-the-badge&color=56BEB8">
    <img alt="Github stars" src="https://img.shields.io/github/stars/lraton/FlopperZiro?style=for-the-badge&color=56BEB8">
  </p>

  <a href="https://trendshift.io/repositories/14256?utm_source=repository-badge&utm_medium=badge&utm_campaign=badge-repository-14256" target="_blank" rel="noopener noreferrer">
    <img src="https://trendshift.io/api/badge/repositories/14256" alt="lraton/FlopperZiro | Trendshift" width="250" height="55"/>
  </a>
  <a href="https://trendshift.io/repositories/14256?utm_source=trendshift-badge&amp;utm_medium=badge&amp;utm_campaign=badge-trendshift-14256" target="_blank" rel="noopener noreferrer"><img src="https://trendshift.io/api/badge/trendshift/repositories/14256/daily?language=C%2B%2B" alt="lraton%2FFlopperZiro | Trendshift" width="250" height="55"/></a>
  
  <p align="center">
    <a href="#-features">Features</a> •
    <a href="#-hardware-architecture">Hardware</a> •
    <a href="#-gallery">Gallery</a> •
    <a href="#-project-roadmap">Roadmap</a> •
    <a href="#-troubleshooting">Troubleshooting</a>
  </p>

</div>

---

## Overview

**FlopperZiro** is a fully open-source, DIY hardware multi-tool built upon the Arduino ecosystem and powered by an STM32 microcontroller. Designed for electronics enthusiasts, security researchers, and makers, it provides a pocket-sized platform to explore hardware protocols, RF signals, NFC/RFID, and BadUSB payloads at a fraction of the cost of commercial alternatives.

> [!IMPORTANT]
> **Disclaimer:** This is an educational and experimental project developed as a hobby. It is not intended to replace professional diagnostic hardware or to be used for unauthorized security testing.

---

## Features

| Subsystem | Capabilities |
| :--- | :--- |
| **BadUSB** | HID emulation and Rubber Ducky script execution directly from MicroSD. |
| **RFID / NFC** | Passive UID scanning, APDU handling, target emulation, and tag storage. |
| **Sub-1 GHz (RF)** | 433 MHz signal capture, replay, and persistent storage on MicroSD. |
| **Infrared (IR)** | IR signal capture, decoding, replay, and SD persistence. |
| **Storage System** | Built-in SD directory browser with dynamic save/load state management. |
| **System Monitor** | Real-time battery percentage and SD storage capacity tracking. |
| **Maker-Friendly** | Fully programmable via the **Arduino IDE** with a [3D-printable enclosure on Printables](https://www.printables.com/model/1142768-flopper-ziro-shell). |

---

## 🔧 Hardware Architecture

| Category | Component / Module | Details |
| :--- | :--- | :--- |
| **MCU** | `STM32-L432KC` | Ultra-low-power ARM Cortex-M4 microcontroller |
| **Sub-GHz RF** | `FS1000A` & `RXB12` | 433 MHz Transmitter & Superheterodyne Receiver |
| **NFC / RFID** | `PN532` | 13.56 MHz controller *(PN7150 currently under evaluation)* |
| **Infrared** | `IR LED` + `IR Receiver` | Standard TX/RX pair driven via `2N2222A` transistor |
| **Display** | `SSD1306 OLED` | 128x64 monochrome display |
| **Storage** | `TF MicroSD Shield` | SPI interface for payloads, signals, and saved states |
| **Power** | `TP4056` + `5V Boost` | Powered by a 3.7V LiPo battery with USB charging |
| **I/O & Misc** | `6x Tactile Buttons` | 6x6x8mm navigation switches + SMD Micro USB port |

---

## Gallery

<div align="center">
  <img src="/img/img-profile.jpg" alt="Side Profile" width="95%">
  <br><br>
  <img src="/img/img-front.jpg" alt="Front View" width="47%">
  &nbsp;
  <img src="/img/img-behind.jpg" alt="Back View" width="47%">
</div>

---

## Project Roadmap

### Software & Firmware
- [x] Resolve SD / SSD1306 SPI & I2C bus conflicts
- [x] Develop core menu navigation system
- [x] Implement SD card directory browser interface
- [x] Integrate save/load states from SD
- [x] Complete RF scanner and transmitter logic
- [x] BadUSB payload integration
- [x] IR signal processing and data formatting
- [ ] **RFID / NFC Subsystem**
  - [x] Read standard UIDs
  - [x] Emulation and APDU handling
  - [x] Implement SD save states for RFID tags
  - [ ] Implement ISO14443-B support

### Hardware & Documentation
- [x] Initial PCB design and fabrication
- [x] Secondary PCB revision
- [ ] `PN7150` module integration and testing
- [ ] Comprehensive code and hardware build documentation

---

## Troubleshooting

> [!TIP]
> **Blank Screen After Upload?**  
> Occasionally, immediately after flashing new firmware via the Arduino IDE, the OLED screen may remain completely black. This is a known hardware timing quirk where the IDE's automatic reset doesn't properly re-initialize the display.  
> **Quick Fix:** Simply open the **Serial Monitor / Debugger** in your Arduino IDE. This triggers a clean software reset over USB, and the device will boot up normally.

---

## Repository Analytics & Star History

<details open>
<summary><b>Click to expand project metrics</b></summary>
<br>
<div align="center">
  <img src="https://repobeats.axiom.co/api/embed/aec99a18c4d9023826a57995bd009c068bbb8197.svg" alt="Repobeats analytics" width="100%">
  <br><br>
  <a href="https://star-history.com/#lraton/FlopperZiro&Date">
    <img src="https://api.star-history.com/svg?repos=lraton/FlopperZiro&type=Date" alt="Star History Chart" width="100%">
  </a>
</div>
</details>
