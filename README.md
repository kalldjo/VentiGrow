# VentiGrow – Smart Greenhouse Ventilation System

VentiGrow is an IoT-based smart greenhouse ventilation system designed to monitor temperature and humidity and regulate greenhouse ventilation automatically. The system uses an ESP32 microcontroller integrated with environmental sensors, actuators, FreeRTOS, and the Blynk IoT platform.

## Project Overview

Maintaining suitable temperature and humidity levels is important for plant growth. VentiGrow addresses this by providing automated ventilation and remote monitoring, allowing users to manage greenhouse conditions through Automatic Mode and Manual Mode.

## Features

- **Real-Time Monitoring:** Measures temperature and humidity using a DHT11 sensor.
- **Automatic Ventilation:** Opens or closes ventilation based on predefined temperature and humidity thresholds.
- **Fan Speed Control:** Adjusts DC fan speed using PWM through an L298N motor driver.
- **Manual Control:** Allows users to control ventilation through the Blynk dashboard.
- **Operating Mode Selection:** Supports Automatic Mode and Manual Mode.
- **Local Interaction:** Uses a physical push button for mode switching and a buzzer for audio feedback.
- **Concurrent Processing:** Uses FreeRTOS tasks to manage sensor readings, control processing, and Blynk communication.

## Hardware Components

| Component | Function |
|---|---|
| ESP32 DevKit V1 | Main microcontroller |
| DHT11 | Temperature and humidity sensor |
| Servo Motor | Opens and closes ventilation |
| L298N Motor Driver | Controls DC fan |
| DC Fan | Provides air circulation |
| Push Button | Switches operating modes |
| Buzzer | Provides audio feedback |

## GPIO Configuration

| Component | ESP32 GPIO |
|---|---|
| DHT11 | GPIO 21 |
| Servo Motor | GPIO 17 |
| L298N IN1 | GPIO 27 |
| L298N IN2 | GPIO 25 |
| L298N ENA | GPIO 26 |
| Buzzer | GPIO 4 |
| Push Button | GPIO 0 |

## System Operation

VentiGrow provides two operating modes:

### Automatic Mode

The system monitors temperature and humidity through the DHT11 sensor.

- Ventilation opens when temperature exceeds **26°C** or humidity exceeds **70%**.
- Ventilation closes when both readings are at or below their respective thresholds.
- The fan turns on when temperature exceeds **26°C**.
- Fan speed is adjusted proportionally to temperature using PWM.

### Manual Mode

Users can control the ventilation through the Blynk dashboard.

- Manual control ON: ventilation opens and the fan runs at maximum PWM.
- Manual control OFF: ventilation closes and the fan stops.

## Software Architecture

The firmware is developed using the Arduino framework on ESP32 with FreeRTOS.

Three main tasks manage system operations:

| Task | Responsibility |
|---|---|
| `taskReadSensor` | Reads temperature and humidity every two seconds |
| `taskProcessing` | Processes sensor data and executes control logic |
| `taskBlynk` | Handles Wi-Fi connectivity and Blynk communication |

FreeRTOS queue and semaphore mechanisms are used for inter-task communication and synchronization.

## Blynk IoT Integration

The Blynk dashboard provides real-time monitoring and remote control.

| Virtual Pin | Function |
|---|---|
| V0 | Temperature |
| V1 | Humidity |
| V2 | Ventilation status |
| V3 | Fan status |
| V4 | Operating mode |
| V5 | Manual ventilation control |

## System Documentation

### 1. Hardware Assembly

Physical implementation of the VentiGrow system, including the ESP32, sensor, servo motor, fan, and other electronic components.

![VentiGrow Hardware Assembly](assets/hardware.png)

### 2. Blynk Dashboard

The dashboard displays real-time temperature, humidity, ventilation status, and fan status, along with operating mode and manual control.

![VentiGrow Blynk Dashboard](assets/blynk-dashboard.png)

### 3. Hardware Schematic

Simplified representation of the hardware connections and GPIO configuration.

![VentiGrow Hardware Schematic](assets/hardware-schematic.png)

### 4. System Flowchart

The flowchart illustrates the software workflow, including sensor acquisition, automatic control decisions, manual operation, and Blynk updates.

![VentiGrow System Flowchart](assets/flowchart.png)

### 5. Serial Monitor

Serial Monitor output showing sensor readings, automatic control decisions, and system status.

![VentiGrow Serial Monitor](assets/serial-monitor.png)

### 6. System Testing

Documentation of the system during functional testing.

![VentiGrow System Testing](assets/system-testing.png)

## Testing and Results

The system was tested through several functional tests:

- DHT11 temperature and humidity readings.
- Automatic ventilation and fan control.
- Manual operation through the physical button and Blynk.
- Wi-Fi connectivity and data transmission.
- FreeRTOS task execution and synchronization.

The test results demonstrated that VentiGrow responded to environmental changes and supported both automatic and manual operation. Local control also continued to operate when the network connection was unavailable.

## Project Report and Demonstration

- **Project Report:** [FinproIoT_Group17.pdf](FinproIoT_Group17.pdf)
- **Demonstration Video:** [Watch VentiGrow Demo](https://youtu.be/GoiS6WtkrPk)

## Repository Structure

```text
VentiGrow/
├── assets/
│   ├── hardware.jpg
│   ├── blynk-dashboard.png
│   ├── hardware-schematic.png
│   ├── flowchart.png
│   ├── serial-monitor.png
│   └── system-testing.jpg
├── include/
├── lib/
├── src/
├── test/
├── FinproIoT_Group17.pdf
├── README.md
└── platformio.ini
```

## Development Tools

- Visual Studio Code
- PlatformIO
- Arduino Framework
- FreeRTOS
- Blynk IoT Platform

## Team – Group 17

| Name | Student ID |
|---|---|
| Djukallita Tafiana Djoewarsa | 2406416573 |
| Ayesha Zelene Faeyza | 2406359166 |
| Thalita Salma | 2406419354 |
| Safina Amarani | 2406415665 |

Department of Electrical Engineering  
Faculty of Engineering, Universitas Indonesia  
2026