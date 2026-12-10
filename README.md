# STM32F7 Flight Controller & Embedded UAV Hardware (KiCad)

Hardware design for an **STM32F722RGT6-based flight controller / embedded UAV board** developed in **KiCad**, integrating inertial/barometric sensing, on-screen display (OSD), power regulation stages, ESC/telemetry interfaces, and protection/debugging circuitry.

---

## 📸 Hardware Preview

| Top View (`TOP.png`) | Bottom View (`BOT.png`) |
| :---: | :---: |
| ![Top View](TOP.png) | ![Bottom View](BOT.png) |

---

## 📌 Hardware Overview & Design Notes

* **MCU Core (`STM32F722RGT6`):** Selected for having at least 4 dedicated hardware UARTs (for ELRS, digital VTX, GPS, and ESC telemetry) without relying on `SoftSerial`, while supporting 8 kHz PID loops and RPM filtering with processing margin on ARM Cortex-M7. Includes external HSE crystal (`8 MHz`) with load capacitors ($C_{ext} = 2\times(C_L - C_{stray})$), `NRST` reset, `BOOT0`/`BOOT1` configuration, and `SWD` debug header.
* **4-Layer PCB & Noise Control:** 4-layer stackup chosen over higher-complexity alternatives to keep routing and ground planes clean, maintain controlled/accessible signal paths, and reduce electromagnetic interference from high-current ESC stages.
* **Sensors & Storage:**
  * `ICM-42688-P` 6-axis IMU (SPI) with local decoupling (`0.1 µF`, `2.2 µF`, `10 nF`).
  * `BMP280` barometric/pressure sensor (I2C) with decoupling and address/interface pin biasing (`CSB`, `SDO`, pull-up on `SDI`).
  * `W25Q128JVSIQ` Serial Flash memory (SPI) for logging/storage.
* **FPV / UAV Peripherals & I/O:**
  * `MAX7456EUL` On-Screen Display (OSD) with `27 MHz` crystal, supply decoupling, and `75 Ω` video signal conditioning/termination.
  * Interfaces for **ESC 4-in-1** (motors, `VBAT`, current sense, telemetry), **GPS**, **ELRS** receiver, **VTX** (including SmartAudio/control), and **Camera**.
  * **WS2812B** RGB LEDs and **buzzer** signaling stage (buzzer wiring/connection implemented for the build; not yet represented inside the exported schematic or 3D render).
* **Power Architecture & Protection:**
  * Step-down switching regulator (`TPS56A3000RGT` with `4.7 µH` power inductor `SRN4018-4R7M` and LC/feedback network; `TPS54302` 5 V reference circuit also consulted during design notes).
  * `ME6211C33M5G` LDO regulator and LC / ferrite (`WE-CBF_0805`) filtering for sensitive rails (`VDD`, `VDDA`, `VDDUSB`, `VCAP` decoupling per STM32F7 guidelines).
  * Battery voltage sensing (`VBAT` divider), reverse/surge protection, and **USB-C** interface with `5.1 kΩ` CC pull-down resistors and `USBLC6-2SC6` ESD protection.

---

## 📁 Repository Files

* `Esquemático.pdf` — Schematic export of the board.
* `LAYER.pdf` — Multi-layer routing and board layer export.
* `TOP.png` & `BOT.png` — Top and bottom visual renders/captures.
* `BOM.csv` — Bill of Materials exported from KiCad (component footprints updated for compact placement; part numbers/descriptions verified during assembly).

---

## 🔧 Status & Next Checks

* **Current Stage:** Schematic, 4-layer layout, visual exports, and BOM prepared for portfolio presentation.
* **Pending Before Fabrication:** Final silkscreen overlap check on dense areas, exact part/footprint verification on components resized for space constraints, and physical bench bring-up after fabrication.

---

## 📫 Contact

**Alejandro Suárez** · Bogotá, Colombia  
Email: [alejandro.suarezg.dev@gmail.com](https://mail.google.com/mail/?view=cm&fs=1&to=alejandro.suarezg.dev@gmail.com)  
LinkedIn: [linkedin.com/in/alejandrosuárezgarcía](https://www.linkedin.com/in/alejandrosu%C3%A1rezgarc%C3%ADa)
