<div align="center">

# 📡 STM32 WiFi Potentiometer Data Sender to ThingSpeak

**Read potentiometers with an STM32 and send the data to the ThingSpeak cloud over WiFi**

![STM32](https://img.shields.io/badge/MCU-STM32F407-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white)
![ESP8266](https://img.shields.io/badge/WiFi-ESP8266-E7352C?style=for-the-badge)
![ThingSpeak](https://img.shields.io/badge/Cloud-ThingSpeak-F5A623?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

[Description](#-description) •
[Schema](#-schema) •
[Hardware](#-hardware-used) •
[Functionalities](#-key-functionalities) •
[License](#-license)

</div>

---

## 📖 Description

[À compléter : décrivez en 2-3 phrases ce que fait le projet.]

This project reads the values of potentiometers using an STM32F407 Discovery board and sends the data over WiFi, through an ESP8266 module and an access point, to the ThingSpeak cloud platform for storage and analysis.

---

## 🗺️ Schema

### Data Flow

<div align="center">

![schema_1] <img width="643" height="104" alt="schema_1" src="https://github.com/user-attachments/assets/bd635035-f7ce-4d72-9063-36ec64f54750" />

</div>

### Project Architecture

<div align="center">

![proj] <img width="741" height="255" alt="proj" src="https://github.com/user-attachments/assets/2c326ede-6efc-4e7e-ba4a-1f92d2cb716b" />



</div>

---

## 🔧 Hardware Used

| Component | Purpose |
|:--|:--|
| 🧠 **STM32F407 Discovery** | Main board: acquires the potentiometer values |
| 🎚️ **Potentiometers (3.3V)** | Analog inputs read through the ADC |
| 📶 **ESP8266** | WiFi module that transmits the data |
| 🌐 **Access Point** | Connects the ESP8266 to the Internet |
| ☁️ **ThingSpeak Cloud** | Data storage and analysis |

---

## ✨ Key Functionalities

| Step | Description |
|:--|:--|
| 📥 **Acquisition** | [À compléter : lecture des potentiomètres] |
| 📤 **Transmission** | [À compléter : envoi des données via l'ESP8266 en WiFi] |
| ☁️ **Storage + Analysis** | [À compléter : stockage et visualisation sur ThingSpeak] |

---

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

<div align="center">

⭐ *If you like this project, don't forget to give it a star!* ⭐

</div>
