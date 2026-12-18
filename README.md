# Bluetooth RC Car

## 📌 Description
A Bluetooth-controlled robotic car built using an Arduino Nano, HC-05 Bluetooth Module, and L298N Motor Driver. It allows users to wirelessly control the car's movements (forward, backward, left, and right) using a smartphone via Bluetooth.

## 🛠️ Components Used
- Arduino Nano
- HC-05 Bluetooth Module
- L298N Motor Driver
- TO Motors (2)
- Wheels (2)
- Car Chassis
- Mini Breadboard
- Battery Holder
- Lithium-ion Batteries (2)
- Jumper Wires

## 🔌 Pin Connections

### HC-05 Bluetooth Module

| HC-05 | Arduino Nano |
|---|---|
| GND | GND |
| VCC | 5V |
| RXD | TXD |
| TXD | RXD |

### L298N Motor Driver

| L298N | Arduino Nano |
|---|---|
| ENA | D9 |
| ENB | D10 |
| IN1 | D2 |
| IN2 | D3 |
| IN3 | D4 |
| IN4 | D5 |
| GND | GND |

### Motors
- Motor A → OUT1 and OUT2
- Motor B → OUT3 and OUT4

### Power Supply
- Battery positive → 12V terminal on L298N
- Battery negative → GND

## ⚙️ How It Works
The HC-05 Bluetooth Module receives commands from a smartphone and sends them to the Arduino Nano. The Arduino processes these commands and controls the L298N Motor Driver, which drives the two motors to move the car in different directions.

## 💻 Software Used
- Arduino IDE
- C++
- Bluetooth Control Application

## 🎯 Objective
To build a wireless remote-controlled car that can move in different directions using Bluetooth technology.


## 📚 What I Learned
Through this project, I learned about Bluetooth communication, motor control, Arduino programming, circuit connections, and troubleshooting electronic systems.
