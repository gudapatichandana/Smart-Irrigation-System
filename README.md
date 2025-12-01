# 🌱 STM32F4 Soil and Water Monitoring System with I2C LCD Display

This project implements a **Soil Moisture and Water Level Monitoring System** on an **STM32F4 microcontroller**, featuring **I2C-based LCD display**, **UART debugging**, and **real-time control** of GPIO outputs (e.g., water pump or alert LEDs).  
It directly uses **CMSIS (register-level programming)** — no HAL or SPL — making it lightweight and educational for embedded systems learners.

---

## 🎥 YouTube Demo

📺 **Watch the full project demo and explanation here:**  
👉 https://youtube.com/shorts/wGg8-n4uOgE?si=etH0olqriGF4dXql

## 🧠 Project Overview

This system continuously monitors:
- **Soil Moisture** via ADC Channel 0  
- **Water Level** via ADC Channel 1  
- Displays readings on a **16x2 I2C LCD (PCF8574 driver)**  
- Sends diagnostic messages via **UART2 (PA2/PA3)**  
- Controls GPIO pins (pump/LED indicators) based on moisture and water thresholds.

If the LCD is not detected at runtime, the system automatically switches to **UART-only mode**.

---

## ⚙️ Features

✅ Real-time ADC reading of soil and water sensors  
✅ I2C communication with bus recovery and reset mechanisms  
✅ LCD initialization and command/data transfer via PCF8574  
✅ UART serial output for debugging and data monitoring  
✅ Automatic control logic for:
- Soil moisture threshold (`MOISTURE_THRESHOLD_ON` / `OFF`)
- Water level threshold (`WATER_LEVEL_THRESHOLD`)
✅ Clean modular structure with clear function separation  
✅ No HAL library — full **register-level STM32F4** implementation

---

## 📡 Hardware Setup

| Component | Connection | Description |
|------------|-------------|-------------|
| **STM32F4xx MCU** | — | Core controller |
| **Soil Moisture Sensor** | `ADC1_IN0 (PA0)` | Analog input for soil moisture |
| **Water Level Sensor** | `ADC1_IN1 (PA1)` | Analog input for water level |
| **LCD 16x2 (I2C - PCF8574)** | `SCL (PB6)` / `SDA (PB7)` | I2C display interface |
| **LED / Pump Indicator 1** | `PC13` | Status / alert output |
| **LED / Pump Indicator 2** | `PC14` | Water control output |
| **Buzzer / Alert** | `PA5` | Water low alert |
| **UART2 (Debug)** | `TX (PA2)` / `RX (PA3)` | 9600 baud serial output |

---

## 🔋 Control Logic

| Condition | Action |
|------------|---------|
| Soil moisture < `MOISTURE_THRESHOLD_ON` | Turn ON water pump (PC14) |
| Soil moisture > `MOISTURE_THRESHOLD_OFF` | Turn OFF water pump (PC14) |
| Water level < `WATER_LEVEL_THRESHOLD` | Activate alert/buzzer (PA5) |
| Water level sufficient | Deactivate alert (PA5) |
| LCD not available | Fall back to UART serial monitoring |

---

## 🧩 Software Architecture

SmartIrrigation.c

├── System & Delay Management
│ ├── SysTick_Handler()
│ ├── delay_ms()
│
├── Peripheral Initialization
│ ├── GPIO_Init()
│ ├── ADC1_Init()
│ ├── UART2_Init()
│ ├── I2C1_Init()
│
├── Sensor Reading & Processing
│ ├── ADC1_Read()
│ ├── Moisture & Water calculations
│
├── Communication Interfaces
│ ├── UART2_SendString()
│ ├── I2C1_Write(), I2C1_Reset(), I2C1_BusRecovery()
│
├── LCD Driver (via PCF8574)
│ ├── LCD_Init()
│ ├── LCD_SendCmd(), LCD_SendData()
│ ├── LCD_SetCursor(), LCD_Print()
│
└── Main Loop
├── Periodic sensor read (500ms)
├── LCD and UART updates
├── Automatic output control


---

## 🛠️ Development Environment

- **IDE:** Keil µVision 5  
- **MCU:** STM32F407xx / STM32F411xx (adjustable)  
- **Clock:** 16 MHz HSI (default)  
- **Programming:** ST-Link V2  
- **Communication:** UART (9600 baud)  

---

## 🧪 Testing & Validation

- Verified I2C communication reliability with **bus recovery on lock-up**  
- Real-time ADC readings compared with calibrated sensor outputs  
- LCD and UART outputs synchronized for consistent reporting  
- GPIO logic tested with LEDs and relays for pump simulation  

---

## 🖥️ Sample Serial Output

Soil + Water Sensor System with LCD
Soil ADC: 3150 Moisture: 23% Water ADC: 2890
Soil ADC: 2200 Moisture: 46% Water ADC: 3100
Soil ADC: 1200 Moisture: 70% Water ADC: 3500


---

## 🧰 Future Improvements

- Add **EEPROM** logging of historical sensor data  
- Integrate **Bluetooth (HC-05)** or **WiFi (ESP8266)** for IoT monitoring  
- Display graphical bar or animated water level indicator on LCD  
- Power-efficient mode using **Sleep/Wakeup** cycles  

---

## 🧑‍💻 Author

**Sandeep Merugumala**  
📘 *Embedded Systems Developer | STM32 & IoT Enthusiast*  
💡 Developed using register-level CMSIS approach for educational clarity.

---

## 📜 License

This project is licensed under the **MIT License** — feel free to use and modify it for educational and research purposes.

---

### ⭐ If you find this project helpful, don’t forget to star the repository!
