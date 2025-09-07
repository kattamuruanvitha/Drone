# Bydroid Drone Project

This repository contains all the essentials for your **Bydroid Drone**—a DIY drone build that’s assembled from basic components and controlled via provided joystick.

---

##  Overview

In this project, you’ll guide viewers through assembling a drone step-by-step using the video tutorial linked below, and then let them fly it. The goal is to make DIY drone assembly and operation accessible and replicable.

---

##  Video Tutorial

Watch the drone assembly and setup process:

<!-- Embedded video -->
[![How to build your drone with Bydroid](https://img.youtube.com/vi/7suCOSNs7UM/0.jpg)](https://youtu.be/7suCOSNs7UM?si=zdRAVYthfzyZKCLT)

---

##  Repository Structure

- `docs/`  
  Contains the PowerPoint presentation (`.pptx`) explaining the design, types, components used.

- `src/`  
  - `firmware/` → Arduino (or ESP32) code  
  - `android-app/` → Android Studio project implementing the Wi-Fi joystick control app

- `README.md`  
  This comprehensive guide you're reading now.

---

##  Key Features

- **DIY assembly** from modular parts (frame, motors, ESCs, flight controller, Wi-Fi module, battery)
- **Wi-Fi control**, allowing your Android device to connect and send flight commands
- **Expandable architecture**—easy addition of GPS, sensors, or camera modules

---

##  Requirements

### Hardware
- Quadcopter frame
- Brushless DC motors + Propellers
- ESCs (Electronic Speed Controllers)
- Flight controller (Arduino or ESP32-based)
- Wi-Fi module (ESP32 or ESP8266) integrated with flight controller
- LiPo battery and power management circuitry

### Software
- Arduino IDE (for firmware upload)
- Android Studio (to build and run the control app)

---





