# The-Clover-Project for Redmi Note 15 5G (kunzite)

 is an AOSP-based custom ROM with Google Pixel extras, designed to provide a clean, smooth, and feature-rich stock Android experience.

---

## 📱 Device Specifications

| Feature | Details |
| :--- | :--- |
| **Device** | Redmi Note 15 5G |
| **Codename** | `kunzite` |
| **Maintainer** | [@kleidione](https://github.com/kleidione) |
| **Android Version** | 17 (Cinnamon Bun) |

---

## 📥 Downloads

| File | Link |
| :--- | :--- |
| **The-Clover-Project ROM & Recovery** | [Download from SourceForge](https://sourceforge.net/projects/kunzite-files/files/clover/) |

---

## 🖼️ Screenshots

<p align="center">
  <img src="./Screenshots/01.png" width="280" alt="Screenshot 01"/>
  <img src="./Screenshots/02.png" width="280" alt="Screenshot 02"/>
</p>

<p align="center">
  <img src="./Screenshots/03.png" width="280" alt="Screenshot 03"/>
  <img src="./Screenshots/04.png" width="280" alt="Screenshot 04"/>
</p>

<p align="center">
  <img src="./Screenshots/05.png" width="280" alt="Screenshot 05"/>
  <img src="./Screenshots/06.png" width="280" alt="Screenshot 06"/>
</p>

<p align="center">
  <img src="./Screenshots/07.png" width="280" alt="Screenshot 07"/>
  <img src="./Screenshots/08.png" width="280" alt="Screenshot 08"/>
</p>

<p align="center">
  <img src="./Screenshots/09.png" width="280" alt="Screenshot 09"/>
  <img src="./Screenshots/10.png" width="280" alt="Screenshot 10"/>
</p>

---

## ⚡ What's Working

- [x] Boot
- [x] Wi-Fi & Bluetooth
- [x] RIL (Calls, SMS, Mobile Data)
- [x] Camera & Camcorder
- [x] Audio / Media Playback
- [x] Fingerprint / Face Unlock
- [x] Sensors & GPS
- [x] VoLTE / VoWiFi

---

## 🛠️ Installation Guide

> ⚠️ **Warning:** Perform a full backup before proceeding. Factory Reset will wipe all internal storage.

1. **Prerequisites:**
   - Unlocked Bootloader.

2. **Flashing Recovery via Fastboot:**
   - Boot your phone into **Fastboot Mode** (`Volume Down + Power`).
   - Connect your device to the PC via USB and flash the recovery image:
     ```bash
     fastboot flash recovery recovery.img
     ```

3. **Flashing Steps:**
   - Boot into **Recovery Mode** (`Volume Up + Power`).
   - Go to **Factory Reset** > **Format Data / Factory Reset** and confirm.
   - Flash Regional Firmware:
     - Go to **Apply update** > **Apply from ADB**.
     - Sideload your regional firmware zip file:
       ```bash
       adb sideload /path/to/Firmware_region.zip
       ```
   - Reboot back into Recovery:
     - Return to the main menu, select **Advanced** > **Reboot to recovery**.
   - Flash Clover ROM:
     - Once back in Recovery, go to **Apply update** > **Apply from ADB**.
     - Sideload the Clover ROM zip file:
       ```bash
       adb sideload /path/to/CloverProject-4.2-xxxxxxx-Community-kunzite-GMS
       ```
   - Select **Reboot system now** and enjoy CloverOS!

---

## License & Credits

- **The-Clover-Project Team** for the base ROM.
