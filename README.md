# 🚗 **IoT Smart Parking System Using RFID**

A modern **IoT-based Smart Parking System** powered by **ESP32** and **RFID technology** to automate vehicle identification, manage parking efficiently, and enhance user convenience through real-time monitoring.

---
![RFID Smart Parking](https://github.com/Arighna1212/RFID-based-Smart-Car-Parking/blob/main/RFID%20SMART%20PARKING.png)


## 📋 **Table of Contents**
- [🎯 Aim](#-aim)
- [🧠 Overview](#-overview)
- [🎯 Objectives](#-objectives)
- [🧩 Components Used](#-components-used)
- [⚙️ Pin Configuration](#️-pin-configuration)
- [💻 Programming Logic](#-programming-logic)
- [📊 Gantt Chart](#-gantt-chart)
- [⚠️ Challenges](#️-challenges)
- [✅ Conclusion](#-conclusion)
- [👥 Team Members](#-team-members)
- [🧾 License](#-license)

---

## 🎯 **Aim**

To **automate and optimize the parking process** using RFID and IoT technologies for identifying vehicles, allocating spaces, and monitoring availability in real time — reducing congestion and improving user experience.

---

## 🧠 **Overview**

🚘 The **IoT Smart Parking System** integrates:
- **RFID technology** for vehicle authentication.
- **IR sensors** for space detection.
- **ESP32 microcontroller** for processing.
- **Blynk IoT platform** for real-time monitoring.

💡 The system tracks:
- Available and occupied slots.  
- Entry and exit of vehicles using RFID.  
- Automatic gate control with servo motors.

---

## 🎯 **Objectives**

- 🔍 **Real-time slot detection** using IR sensors.  
- 🚗 **Automatic gate control** using RFID authentication.  
- 🌐 **IoT-based monitoring** via Blynk dashboard.  
- ⏱️ **Reduced waiting time** and traffic congestion.  
- 🔐 **Enhanced security** with authorized vehicle access.  
- 📈 **Scalability** for integration with mobile apps & payment gateways.

---

## 🧩 **Components Used**

| Component | Description | Quantity | Icon |
|------------|--------------|-----------|------|
| **ESP32** | Microcontroller | 1 | 🧠 |
| **RC522 RFID Module** | Reads RFID tags for car identification | 1 | 📶 |
| **RFID Cards** | Unique car IDs | 4 | 💳 |
| **16x2 LCD + I2C** | Displays slot availability | 1 | 💡 |
| **MG90 Servo Motors** | Controls entry & exit gates | 2 | ⚙️ |
| **IR Sensors** | Detects car presence | 4 | 🔦 |
| **Buzzer** | Audio feedback | 1 | 🔊 |
| **LEDs** | Entry/Exit indication | 5 | 💡 |
| **Vero Board / Breadboard** | Circuit assembly | 1 | 🔌 |
| **Jumper Wires & Resistors** | Circuit connections | Various | 🧵 |
| **Battery (3.3V)** | Power source | 2 | 🔋 |

---

## ⚙️ **Pin Configuration**

### 🔐 RFID Module → ESP32
| RFID Pin | ESP32 Pin |
|-----------|------------|
| SDA | GPIO 5 |
| SCK | GPIO 18 |
| MOSI | GPIO 23 |
| MISO | GPIO 19 |
| RST | GPIO 22 |
| VCC | 3.3V |
| GND | GND |

### 💡 LCD (I2C) → ESP32
| LCD Pin | ESP32 Pin |
|----------|------------|
| SDA | GPIO 21 |
| SCL | GPIO 22 |
| VCC | 3.3V |
| GND | GND |

### 🚪 Servo Motors
| Motor | ESP32 Pin |
|--------|------------|
| Entry Gate | GPIO 26 |
| Exit Gate | GPIO 27 |

### 🔦 IR Sensors
| Sensor | ESP32 Pin |
|---------|------------|
| Slot 1 | GPIO 32 |
| Slot 2 | GPIO 33 |
| Slot 3 | GPIO 34 |
| Slot 4 | GPIO 35 |

---

## 💻 **Programming Logic**

> The project is coded in **Arduino (C++)** and uses libraries like `Blynk`, `ESP32Servo`, and `MFRC522`.

**Core Functionalities:**
- RFID tag validation for authorized vehicles.
- Real-time data update to **Blynk Dashboard** and **Google Sheets**.
- Servo-based gate automation for entry and exit.
- LCD displays live slot status (Empty/Full).
- IR sensors continuously detect vehicle presence.

**Tech Stack:**
- 🧠 **Microcontroller:** ESP32  
- ☁️ **IoT Platform:** Blynk Cloud  
- 🔗 **Communication:** SPI, I2C  
- 🧾 **Data Logging:** Google Sheets (via HTTP POST API)  
- 🧰 **IDE:** Arduino IDE  

---

## 📊 **Gantt Chart (Development Timeline)**

| Task | 09 Sept | 10 Sept | 11 Sept | 12 Sept | 13 Sept | 14 Sept | 15 Sept | 16 Sept | 17 Sept | 18 Sept | 19 Sept |
|------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|
| Planning | ✅ | ✅ |  |  |  |  |  |  |  |  |  |
| Implementation |  | ✅ | ✅ | ✅ | ✅ | ✅ |  |  |  |  |  |
| Designing |  |  |  | ✅ | ✅ | ✅ | ✅ |  |  |  |  |
| Finishing Up |  |  |  |  |  |  | ✅ | ✅ | ✅ | ✅ | ✅ |

---

## ⚠️ **Challenges**

1. 🔌 **IoT Integration Issues** – Synchronizing hardware and software components.  
2. 📡 **RFID Signal Interference** – Required fine calibration for accuracy.  
3. ⏱️ **Real-Time Data Processing** – Optimizing ESP32 and Blynk updates.  
4. 🌐 **Network Latency** – Ensuring stable Wi-Fi for Blynk and Google Sheets.  
5. 🔋 **Power Management** – Maintaining efficiency with 3.3V components.  
6. 🔐 **Data Security** – Implementing authentication for RFID and cloud data.  
7. ⚙️ **Hardware Availability** – Compatibility issues with sensors and modules.

---

## ✅ **Conclusion**

The **IoT Smart Parking System Using RFID** demonstrates the power of IoT and automation in addressing modern parking challenges.

🏁 **Key Takeaways:**
- Automated vehicle detection & authentication.
- Real-time parking space monitoring.
- IoT integration with Blynk and Google Sheets.
- Scalable architecture for future upgrades (e.g., payment, app integration).

---
## 🧾 **License**

This project is licensed under the **MIT License**.  
Feel free to modify, use, and share with proper credit to the original authors.

---

### 💡 _Developed at_  
**Haldia Institute of Technology**  
Department of Electronics and Communication Engineering 🧠  
Guided by: Dr. Dibyendu Chowdhury, Dr. Avisankar Roy, Prof. Surajit Mukherjee, Prof. Tirthadip Sinha
