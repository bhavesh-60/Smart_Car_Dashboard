# 🚗 Smart Car Dashboard

![License](https://img.shields.io/badge/license-MIT-blue.svg) ![Platform](https://img.shields.io/badge/platform-STM32%20%7C%20ESP32-orange) ![RTOS](https://img.shields.io/badge/OS-FreeRTOS-green) ![IoT](https://img.shields.io/badge/Cloud-AWS%20IoT-yellow)

## 📖 Overview
A real-time automotive dashboard and telematics system designed with an **STM32F407VGT6 (ECU)** and **ESP32 (Gateway)**. It features **FreeRTOS** for multitasking, **CAN Bus** for robust communication, **AWS IoT** for remote cloud monitoring, and visualizes vehicle parameters locally on a **DWIN DMG80480C070_04WTC** Display.

[cite_start]The system emulates a real-world vehicle architecture by separating critical sensor acquisition (ECU) from connectivity and visualization tasks (Gateway), ensuring reliability and safety[cite: 8, 28].

## ✨ Key Features
* **Dual-Microcontroller Architecture**: 
    * [cite_start]**STM32F407VGT6**: Acts as the main ECU handling sensor data acquisition and safety logic[cite: 90].
    * [cite_start]**ESP32**: Acts as the Telematics Gateway for Cloud and Display interfacing[cite: 94].
* [cite_start]**Real-Time Multitasking**: Implements **FreeRTOS** on the STM32 to manage sensor reading, CAN transmission, and system monitoring tasks deterministically[cite: 68, 246].
* [cite_start]**Robust Communication**: Uses the **CAN Bus (Controller Area Network)** protocol for noise-immune data transfer between the ECU and Gateway[cite: 21, 104].
* [cite_start]**Cloud Connectivity**: Publishes real-time vehicle telemetry (Speed, Battery SOC, Temp) to **AWS IoT Core** via MQTT[cite: 26, 84].
* [cite_start]**HMI Display**: Features a **DWIN DMG80480C070_04WTC** (7-inch) intelligent display for high-quality, low-latency dashboard visualization[cite: 111, 112].

## 🛠️ Hardware Architecture

| Component | Role | Interface |
| :--- | :--- | :--- |
| **STM32F407VGT6** | Primary ECU (Sensor Node) | CAN, ADC, GPIO |
| **ESP32 Dev Module** | Gateway ECU | WiFi, SPI, UART |
| **DWIN DMG80480C070_04WTC** | Dashboard Display | UART (DGUS Protocol) |
| **SN65HVD230** | CAN Transceiver | Physical Layer (CANH/CANL) |
| **MCP2515** | CAN Controller | SPI (for ESP32) |
| **Sensors** | Data Input | ACS712, LM35, Voltage Divider, LM393 |

## ⚙️ Tech Stack
* **Embedded C/C++**: Core firmware logic.
* **FreeRTOS**: Real-time operating system kernel.
* **Communication Protocols**: CAN (ISO 11898), UART, SPI, I2C.
* **IoT Protocols**: MQTT, JSON.
* **Cloud Services**: AWS IoT Core, AWS DynamoDB (optional for logging).
* **Tools**: STM32CubeIDE, Arduino IDE, DWIN DGUS Tool.

## 🚀 Getting Started

### 1. STM32 Configuration
The STM32 firmware is located in the `STM32_ECU` folder. [cite_start]It is configured to read sensors every 50ms and transmit CAN frames every 100ms[cite: 250, 253].
* Import the project into **STM32CubeIDE**.
* Build and flash to the STM32F407 Discovery Board.

### 2. ESP32 Gateway Configuration
The ESP32 firmware is located in the `ESP32_Gateway` folder.
* Open the project in **Arduino IDE**.
* Update `secrets.h` with your Wi-Fi credentials and AWS Endpoint.
* Flash to the ESP32 module.

### 3. DWIN Display Setup
* Use the **DGUS II** software to load the UI project files from the `DWIN_Display` folder.
* Copy the `DWIN_SET` folder to an SD card and flash the display.

## 🔌 Pin Configuration (Simplified)
* **CAN Bus**: STM32 (PA11/PA12) <-> SN65HVD230 <-> CAN Bus <-> MCP2515 <-> ESP32 (SPI).
* **Display**: ESP32 (UART2 TX/RX) <-> DWIN Display (RX/TX).

## 📄 License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
