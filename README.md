# Smart Home Automation

An Arduino-based smart home prototype designed to automate lighting and a servo-controlled door using ultrasonic distance detection.

The project demonstrates the integration of sensors, actuators and embedded programming in a miniature smart home system.

## Project Overview

This prototype uses an Arduino UNO R3 to detect nearby objects and trigger different automated actions.

An HC-SR04 ultrasonic sensor continuously measures the distance of objects in front of the system.

Depending on the measured distance:
- **Automatic lighting:** Four LEDs turn on when an object approaches within 40 cm.
- **Automatic door:** A servo motor activates when an object approaches within 10 cm.
- **Automatic reset:** The lighting and door return to their inactive states when the object moves away.

## Features

- Real-time ultrasonic distance detection.
- Automatic LED lighting.
- Servo-controlled door mechanism.
- Distance-based automation.
- State management using Boolean variables.
- Arduino C++ programming.

## Hardware Components

| Component | Purpose |
|---|---|
| Arduino UNO R3 | Main microcontroller |
| HC-SR04 | Ultrasonic distance sensor |
| SG90 Servo Motor | Door mechanism |
| 4 LEDs | Automated lighting |
| Breadboard | Circuit assembly |
| Jumper wires | Electrical connections |

## Wiring

| Component | Arduino Pin |
|---|---|
| HC-SR04 TRIG | 10 |
| HC-SR04 ECHO | 11 |
| SG90 Signal | 9 |
| LED 1 | 2 |
| LED 2 | 3 |
| LED 3 | 4 |
| LED 4 | 5 |

The sensor and servo also require appropriate power and GND connections.

## Operating Logic

| Detection distance | System response |
|---|---|
| Below 10 cm | Lights ON + Door opens |
| 10–40 cm | Lights ON |
| Above 40 cm | Lights OFF + Door closes |
| No valid detection | System resets |

## Software

The project was programmed using the **Arduino IDE** in C++.

### Libraries

- `Servo.h` — Servo motor control.
- `NewPing.h` — Ultrasonic sensor measurements.

### Main Parameters

```cpp

const int DISTANCE\_LED = 40;

const int DISTANCE\_DOOR = 10;

const int SERVO\_PORT = 9;

```

These constants define the detection thresholds and servo signal pin.

## Project Structure

```text

smart-home-automation/

│

├── README.md

├── .gitignore

│

├── images/

│   ├── exterior.jpg

│   ├── interior.jpg

│   

│

├── src/

│   └── smarthome/

│       └── smarthome.ino

│

└── docs/

&#x20;   └── wiring.md

```

## Visual Documentation

### Exterior View

![Smart Home Exterior](images/exterior.jpg)

### Interior View

![Smart Home Interior](images/interior.jpg)

## Learning Objectives

Through this project, I explored:

- Microcontroller programming with Arduino.
- Ultrasonic distance measurement.
- Digital output control.
- Servo motor positioning.
- Conditional logic and state management.
- Hardware and software integration.

## Future Improvements

- Add an LDR for automatic lighting based on ambient brightness.
- Introduce adjustable detection thresholds.
- Improve the mechanical door system.
- Add a real-time clock for scheduled automation.
- Expand the system with additional sensors.

---

**Project:** Smart Home Automation
**Platform:** Arduino UNO R3
**Language:** C++
**Development Environment:** Arduino IDE
**Status:** Prototype
