# IoT-Based Surveillance Car

<text></text>

## Overview

This project is an IoT-based surveillance car developed using the ESP32-CAM. It combines a mobile platform with live camera streaming and browser-based movement control.

The prototype can create its own Wi-Fi hotspot, so a nearby device can connect to the car without requiring an external internet connection.

## Main features

- Live video streaming using the ESP32-CAM and OV2640 camera.
- Remote vehicle movement control through a web interface.
- Wi-Fi hotspot operation without an external internet connection.
- Pan-and-tilt camera movement using servo motors.
- Browser-based communication using HTML and WebSockets.

## Hardware used

| Component | Purpose |
|---|---|
| ESP32-CAM | Camera streaming and Wi-Fi control |
| OV2640 camera | Live video capture |
| Motor driver | Controls the DC motors |
| DC motors | Vehicle movement |
| Servo motors | Camera pan-and-tilt movement |

## Software and communication

- HTML-based web control interface.
- WebSockets for communication between the device and browser interface.
- ESP32-CAM firmware for camera streaming and control.

## How it works

1. The ESP32-CAM starts a Wi-Fi hotspot.
2. A phone or computer connects to that hotspot.
3. The user opens the car's web control interface.
4. The camera stream is viewed through the interface.
5. Movement commands are sent to control the DC motors.
6. Servo motors adjust the camera direction.

## Recognition

- **Second Prize – College Project Expo**, for the IoT-Based Surveillance Car.

## Project status

This page documents the project based on the available project description. The exact source code, wiring diagram, pin mapping, tested operating range and demonstration video have not yet been added.

## Future documentation

- Add verified source code.
- Add a clear circuit/wiring diagram.
- Add the exact pin connections.
- Add project photographs and a demo video.
