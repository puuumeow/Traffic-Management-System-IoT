# Traffic-Management-System-IoT
# Smart Traffic & Safety Management System — Cisco Packet Tracer IoT Project

## Overview

This project is an IoT-based Smart Traffic and Safety Management System designed and simulated using Cisco Packet Tracer. It integrates multiple IoT sensors and actuators to automate traffic control, fire detection, and environmental monitoring through a centralized gateway.

The system demonstrates how IoT devices can coordinate using rule-based block programming to improve road safety and emergency response.

---

## Features

* Motion-based pedestrian detection
* Automated traffic signal control using RGB LED
* LCD status display for driver instructions
* Fire detection and automatic sprinkler activation
* Smoke detection with siren alert
* Water level monitoring for safety usage tracking
* Central IoT gateway connectivity
* Smartphone-based remote monitoring
* Webcam-based area monitoring

---

## System Components

### Traffic Control Section

* Motion Sensor
* Webcam
* MCU Board
* RGB LED (Traffic Light Logic)
* LCD Display

**Logic:**
When pedestrian motion is detected, the MCU triggers traffic control logic → LED turns red → LCD shows STOP/DRIVE status.

---

### Fire & Safety Section

* Fire Monitor Sensor
* Smoke Detector
* Siren
* Fire Sprinkler
* Lawn Sprinkler

**Logic:**
If fire or smoke is detected → alert triggered → sprinklers activate → siren warning enabled.

---

### Monitoring Section

* Home Gateway
* Smartphone Controller
* Water Level Monitor
* Connected IoT devices

**Logic:**
All IoT devices are connected through the gateway and can be monitored remotely via smartphone interface.

---

## File Included

* `SmartTrafficManagementSystem.pkt` — Main Cisco Packet Tracer project file

---

## How to Run

1. Install Cisco Packet Tracer (IoT-enabled version).
2. Download the `.pkt` file from this repository.
3. Open the file using Packet Tracer.
4. Switch to Simulation Mode if needed.
5. Trigger sensors (motion/fire/smoke) to observe automated responses.

---

## Demonstration

See the project in action (screen recording):
https://www.linkedin.com/posts/puumeow_iot-smartcity-trafficmanagement-activity-7365780467582726146-poBl?utm_source=share&utm_medium=member_desktop&rcm=ACoAAEZmgXkBAztCzFBIDC7NzQJPrCwHm98sV2Y

---

## Learning Outcomes

* IoT device integration
* Block-based rule programming
* Sensor–actuator automation
* Gateway-based IoT networking
* Smart traffic and safety workflow design

---

## Author

Undergraduate project — Information & Communication Engineering
IoT Simulation using Cisco Packet Tracer

---
