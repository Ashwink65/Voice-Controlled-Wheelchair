# Freedom in Motion: Voice-Controlled Assistive Wheelchair ♿

An affordable, Arduino-based hands-free mobility prototype controlled via smartphone voice commands over Bluetooth, designed to assist individuals with severe physical disabilities.

## 🎯 Problem Statement
Individuals with quadriplegia, ALS, or severe arthritis often cannot operate traditional joystick-controlled wheelchairs, while commercial voice/brain-controlled systems are prohibitively expensive. This project provides a low-cost, reliable hands-free control unit.

## 🛠️ Hardware & Components
- **Microcontroller:** Arduino Uno R3
- **Wireless Communication:** HC-05 Bluetooth Module
- **Motor Driver:** L298N Dual H-Bridge Motor Driver
- **Actuators:** 2× DC Motors
- **Power Supply:** 2× Lithium Batteries (separate motor power + common ground)
- **User Interface:** Android Smartphone with Bluetooth Voice Control App

## ⚙️ How It Works
1. The user speaks a voice command (e.g., `"forward"`, `"left"`, `"right"`, `"stop"`, `"slow"`) into the smartphone app.
2. The app converts speech to text and transmits the command over **Bluetooth (HC-05)** to the Arduino Uno R3.
3. The Arduino also supports wired **Serial Monitor** commands for debugging.
4. Based on the parsed command, the Arduino sends PWM & logic signals to the **L298N Motor Driver** to drive the DC motors.

## ✨ Capabilities
- Basic movement: **Forward**, **Reverse**, and **Stop**
- Precise turning: **90° Left & Right** turns
- Advanced maneuver: **180° U-Turn** command
- Variable speed control: **Slow**, **Medium**, **Fast**
- Automatic resumption of forward/reverse motion after turns

## 🔮 Future Scope
- HC-SR04 ultrasonic sensors for automatic obstacle avoidance
- Physical Emergency Stop button
- MPU-6050 gyroscope for tilt detection & safety alerts
- Battery voltage monitoring

## 👥 Team
- **Ashwin Kumar M**, Nithin A V, Jackson David R, Abhishek K (ECE, SRM Institute of Science and Technology, Ramapuram)
