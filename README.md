# 🐆 Cheetah DIY — 2-Axis Digital Bubble Level & Angle Finder


https://github.com/user-attachments/assets/54de2add-90c8-4206-a680-bcf641894ecd

<img width="2048" height="2048" alt="Gemini_Generated_Image_xp2853xp2853xp28" src="https://github.com/user-attachments/assets/4850c002-b379-4f66-b60d-3a7e3e7aa897" />


A compact, workshop-grade **Digital Spirit Level & Angle Finder** built with the **ESP32-C6 Super Mini**, a **1.28" GC9A01 Round TFT Display**, and a **BMI160 6-Axis IMU**.

---

### ✨ Features
* **Dual-Axis Tilt Readout:** Real-time X (Roll) and Y (Pitch) angle display with `0.1°` resolution.
* **50 FPS Flicker-Free UI:** Custom circular bezel, concentric target rings, and 3D virtual bubble that locks green when level (`±0.4°`).
* **ABS / REL Modes:**
  * **Button 1 (`GPIO 18`):** Zeroes the current angle (**REL Mode**) to easily measure `45°` or `90°` angles relative to any reference surface.
  * **Button 2 (`GPIO 19`):** Short press returns to **Absolute Horizon (`ABS Mode`)**; hold for **2 seconds** to run permanent factory zero calibration saved to NVS flash.

---

### 📌 Wiring Pinout (ESP32-C6 Super Mini)

| Component | Pin | ESP32-C6 Pin | Notes |
| :--- | :--- | :--- | :--- |
| **GC9A01 Display** | `VCC` | `3.3V` | Power |
| | `GND` | `GND` | Ground |
| | `SCL / SCK` | `GPIO 4` | SPI Clock |
| | `SDA / MOSI` | `GPIO 6` | SPI Data |
| | `DC` | `GPIO 2` | Data / Command |
| | `CS` | `GPIO 7` | Chip Select |
| | `RES / RST` | `GPIO 3` | Reset |
| **BMI160 IMU** | `VCC` | `3.3V` | Power |
| | `GND` | `GND` | Ground |
| | `SDA` | `GPIO 0` | I2C Data |
| | `SCL` | `GPIO 1` | I2C Clock (50kHz) |
| | `CSB` | `3.3V` | Forces I2C Mode |
| | `SDO` | `GND` | Sets I2C Address to `0x68` |
| **Push Buttons** | `BTN 1 (ZERO/REL)` | `GPIO 18` & `GND` | Internal Pull-up |
| | `BTN 2 (ABS/CAL)` | `GPIO 19` & `GND` | Internal Pull-up |

---

### ⬇️ Download & Flash Firmware (No Coding Required)
1. Go to the **[Releases](../../releases)** section on the right side of this page and download the compiled firmware `.bin` files.
2. Connect your **ESP32-C6 Super Mini** to your PC via USB.
3. Open the official online flasher **[ESP Tool JS](https://espressif.github.io/esptool-js/)** in Chrome or Edge.
4. Click **Connect**, select the `.bin` files with their flash offsets, and click **Program**.

---

### 🖨️ 3D Printable Enclosure (STL)
Download the custom 3D printable case files on **Cults3D** and watch the full build tutorial on the **Cheetah DIY** YouTube channel!
