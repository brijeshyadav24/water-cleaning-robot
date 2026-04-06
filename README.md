# 🚀 Water Cleaning Robot

An automated WiFi-controlled water cleaning robot designed to remove floating waste such as plastic, leaves, and debris from water bodies like ponds and lakes. This project helps reduce water pollution using a simple and cost-effective robotic system.

---

## 🔧 Features
- WiFi-based control using ESP8266  
- Forward, Backward, Left, Right movement  
- Speed control (0–1023 PWM)  
- Buzzer (horn) control  
- LED light ON/OFF  
- Mobile control using MIT App Inventor  

---

## 🛠️ Components Used
- ESP8266 (NodeMCU)  
- L298N Motor Driver  
- DC Motors  
- Battery (7–12V)  
- Buzzer  
- LED  
- Connecting wires  

---

## ⚙️ Working Principle
The robot connects to WiFi and hosts a web server. Commands sent from a mobile app or browser control the motors through the L298N driver. It moves over water and collects floating waste using a front mechanism.

---

## 🔌 Circuit Connections
- D1 → ENA  
- D2 → IN1  
- D3 → IN2  
- D4 → IN3  
- D5 → IN4  
- D6 → ENB  
- D7 → Buzzer  
- D8 → LED  

---

## 📱 Control Commands
Use the following commands in mobile app or browser:

| Action        | URL Example              |
|--------------|--------------------------|
| Forward      | /?State=F               |
| Backward     | /?State=B               |
| Left         | /?State=L               |
| Right        | /?State=R               |
| Stop         | /?State=S               |
| Horn         | /?State=V               |
| Light ON     | /?State=W               |
| Light OFF    | /?State=w               |

---

## 📂 Project Structure
---

## 🚀 How to Run
1. Upload code to ESP8266 (NodeMCU)  
2. Connect robot to WiFi  
3. Open Serial Monitor and note IP address  
4. Use mobile app or browser to control robot  

---

## 🌍 Applications
- Water pollution control  
- Pond and lake cleaning  
- Smart city waste management  
- Industrial water cleaning  

---

## 🔮 Future Improvements
- Solar-powered system  
- AI-based waste detection  
- GPS tracking  
- IoT monitoring system  

---

## 🤝 Contributors
- Your Name  
- Team Members  

---

## 📌 License
This project is open-source and free to use.
