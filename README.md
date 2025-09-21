# IoT Health Monitor Scale

An IoT-based prototype medical scale designed to measure and monitor **body weight, SpO₂, heart rate, temperature, and ambient humidity**.  
All collected data is processed and transmitted to **Firebase Realtime Database**, then displayed on an **LCD1604**, **web dashboard**, and **Android mobile app**.  

> Current prototype uses a 5kg load cell, which limits weight measurement to objects < 5kg. However, the system can be scaled up to human body weight with higher-capacity load cells.

---

## ✨ Features
- **SpO₂ & Heart Rate Monitoring** using MAX30102.  
- **Weight Measurement** using Load Cell + HX711.  
- **Temperature & Humidity Monitoring** with DHT11.  
- Real-time display on **LCD1604**.  
- Data transmission via **UART (PIC16F877A → ESP32)**.  
- Cloud storage with **Firebase Realtime Database**.  
- Visualization and alerts via **web dashboard** and **Android mobile app**.  

---

## 🛠️ Hardware
- **Main MCU**: PIC16F877A  
- **WiFi Module**: ESP32 NodeMCU  
- **Sensors**:  
  - MAX30102 (SpO₂, Heart Rate)  
  - Load Cell 5kg + HX711 (Weight)  
  - DHT11 (Temperature, Humidity)  
- **Display**: LCD1604  
- **Power Supply**: 5V  

---

## 💻 Software
- **Languages**: C (PIC), Arduino (ESP32), HTML/CSS/JS (Website), Flutter (Mobile App)  
- **Database**: Firebase Realtime Database  
- **Protocols**: UART, I2C  

---

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/username/IoT-Health-Monitor-Scale.git
2. Flash the PIC16F877A with the main firmware to read sensor data.
3. Upload ESP32 code (Arduino IDE / PlatformIO) to handle WiFi + Firebase communication.
4. Open the website or Android app to monitor health metrics in real time.

## 📌 Future Improvements
- Replace 5kg load cell with high-capacity (60–150kg) for real human body weight measurement.
- Integrate more health parameters.
- Improve UI/UX for web and mobile app.
- Add AI-based data analysis and smart health alerts.

## 👥 Team Members

Nguyễn Thành Đạt – 22139013
Phạm Minh Thức – 22139070
