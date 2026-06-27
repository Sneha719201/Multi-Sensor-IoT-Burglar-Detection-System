# Intelligent Multi-Sensor IoT Burglar Detection System

## Overview

The **Intelligent Multi-Sensor IoT Burglar Detection System** is an embedded security solution designed to improve the reliability of intrusion detection using a multi-sensor verification approach. Unlike traditional alarm systems that rely on a single sensor and often produce false triggers, this project combines multiple sensor inputs to validate suspicious activity before generating an alert.

The system uses an **ESP32-CAM**, an **Infrared (IR) sensor**, and a **Force Sensitive Resistor (FSR)**. The IR sensor detects the presence of an object or person near the entry point, while the FSR detects pressure-based interaction, such as someone stepping on a monitored surface. An intrusion alert is generated only when the predefined sensor conditions are satisfied, reducing false alarms and improving system accuracy.

This project demonstrates the practical application of **Embedded Systems, Internet of Things (IoT), Sensor Fusion, Real-Time Monitoring, and Smart Security Systems** in developing a low-cost and scalable security solution.

---

## Problem Statement

Conventional residential security systems often depend on single-sensor architectures. These systems are prone to false alarms caused by environmental disturbances, moving objects, pets, accidental movements, or sensor limitations. Frequent false alerts reduce user confidence and limit the effectiveness of such systems in real-world conditions.

The objective of this project is to design a low-cost intelligent security system that improves intrusion detection reliability by combining multiple sensor inputs and validating suspicious activity before generating alerts.

---

## Objectives

* Design an embedded intrusion detection system using low-cost hardware components.
* Reduce false alarm generation through multi-sensor verification.
* Implement real-time monitoring of entry-point activity.
* Explore IoT-based approaches for smart security applications.
* Develop a scalable architecture suitable for future smart-home integration.

---

## System Architecture

The system consists of the following major components:

### ESP32-CAM

The ESP32-CAM acts as the central processing unit of the system. It receives sensor inputs, processes the intrusion detection logic, and manages the alert mechanism. It also provides scope for future image capture and IoT-based monitoring.

### Infrared (IR) Sensor

The IR sensor detects the presence of an object or individual crossing a monitored region near an entry point.

### Force Sensitive Resistor (FSR)

The FSR measures applied pressure and helps determine whether physical interaction has occurred within the monitored area, such as a person stepping on a designated surface.

### Intrusion Detection Logic

The system continuously evaluates sensor readings and applies predefined decision rules to determine whether an intrusion event has occurred.

### Alert Mechanism

When intrusion conditions are satisfied, the system triggers an alert event. This alert mechanism can be extended in the future to support image capture, wireless notifications, cloud logging, or mobile application integration.

---

## Working Principle

The system continuously monitors inputs from both the IR sensor and the Force Sensitive Resistor.

1. The IR sensor detects the presence of a person or object near the protected area.
2. The FSR monitors pressure changes caused by footsteps or physical interaction.
3. Sensor readings are analyzed by the ESP32-CAM.
4. Multi-sensor verification logic is applied.
5. If intrusion criteria are satisfied, an alert event is generated.
6. Future versions can trigger image capture, wireless notifications, cloud updates, or remote monitoring.

This approach reduces false alarms compared to single-sensor systems by requiring multiple indicators of intrusion before triggering an alert.

---

## Technologies Used

### Hardware

* ESP32-CAM
* Infrared (IR) Sensor
* Force Sensitive Resistor (FSR)
* Jumper Wires
* Breadboard
* USB Power Supply

### Software

* Arduino IDE
* Embedded C/C++
* ESP32 Development Framework

### Concepts

* Embedded Systems
* Internet of Things (IoT)
* Sensor Fusion
* Real-Time Monitoring
* Intrusion Detection Systems
* Smart Security Systems
* Hardware-Software Integration

---

## Key Features

* Multi-sensor intrusion verification
* Reduced false alarm generation
* Real-time monitoring capability
* Low-cost and scalable design
* Modular architecture for future expansion
* Suitable for smart-home security applications
* Embedded and IoT-based implementation

---

## Applications

* Residential Security Systems
* Smart Homes
* Office Access Monitoring
* Laboratory Security
* Warehouse Protection
* IoT-Based Surveillance Systems
* Educational Embedded Systems Projects

---

## Future Enhancements

* Automatic image capture using ESP32-CAM
* Wireless notification through Bluetooth or Wi-Fi
* Mobile application integration
* Cloud-based event logging
* AI-assisted intrusion classification
* Face recognition for authorized access control
* Remote monitoring dashboard

---

## Learning Outcomes

This project provided practical experience in:

* Embedded Systems Design
* ESP32 Development
* Sensor Interfacing
* Real-Time Data Acquisition
* Hardware-Software Integration
* IoT System Architecture
* Security System Development
* Engineering Problem Solving

---

## Project Status

Research manuscript and system documentation are currently under preparation. Development and testing of advanced security features are ongoing.

---

## Author
Sneha Subhash T 

B.Tech Electronics and Computer Engineering
Amrita Vishwa Vidyapeetham
