# 🎯 Servo Motor Control with Ultrasonic Sensor

An Arduino project demonstrating how to control a **Servo Motor** using an **HC-SR04 Ultrasonic Sensor**. The system detects the distance between the sensor and an object, rotates the servo when the object is within the specified range, and returns it to its initial position when the object moves away.

---

## ✨ Features

- 🎯 Controls a Servo Motor
- 📡 Measures distance using an HC-SR04 Ultrasonic Sensor
- 📏 Detects objects within **10 cm**
- 🔄 Rotates the servo automatically when an object is detected
- ↩️ Returns the servo to its initial position when the object moves away
- ⚙️ Adjustable detection distance
- 🔧 Easy to modify the servo rotation angle

---

## 🛠️ Components

- Arduino Uno
- Servo Motor
- HC-SR04 Ultrasonic Sensor
- Breadboard
- Jumper Wires

> **Optional Components**
> - LED
> - 220Ω Resistor

---

## 💻 Software

- Arduino IDE

---

## 📷 Hardware Setup


![Hardware Setup](Project2-Circuit.png)

---

## 🎥 Demonstration

Watch the hardware demonstration here:

**▶️ [Demo Video](Project2-Demo.mp4)**

---

## 🚀 How It Works

1. The HC-SR04 continuously measures the distance to nearby objects.
2. If an object is detected within **10 cm**, the servo rotates to the programmed angle.
3. When the object moves away, the servo returns to its initial position.
4. The detection distance and servo angle can be easily adjusted in the Arduino code.

---

## 📚 Learning Outcomes

- Arduino Programming
- Servo Motor Control
- HC-SR04 Ultrasonic Sensor
- Distance Measurement
- Embedded Systems Programming
- Circuit Design
- Real Hardware Implementation

---

## 📁 Repository Structure

```
servo-ultrasonic-control/
│
├── Arduino_Code.ino
├── Project2-Circuit.png
├── Project2-Demo.mp4
└── README.md
```

## 👨‍💻 Author

**Ghaith**
