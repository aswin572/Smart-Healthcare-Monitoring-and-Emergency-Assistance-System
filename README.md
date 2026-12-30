# ARM-Based Patient Health Monitoring System

An ARM7-based real-time patient health monitoring system developed using the **LPC2129 microcontroller**. The system monitors blood oxygen saturation (SpO2) using the MAX30102 pulse oximeter sensor and body temperature using the LM35 temperature sensor.

It also integrates an RTC for real-time date and time monitoring. The measured health parameters are transmitted through UART communication for continuous monitoring. An LED and buzzer provide alerts when the measured temperature exceeds the configured threshold of 38°C.

## Table of Contents

1. [Features](#features)
2. [System Architecture](#system-architecture)
3. [Hardware and Software Requirements](#hardware-and-software-requirements)
4. [Communication Protocols](#communication-protocols)
5. [Pinout and Peripheral Configuration](#pinout-and-peripheral-configuration)
6. [Repository Structure](#repository-structure)
7. [How It Works](#how-it-works)
8. [Build and Flash](#build-and-flash)
9. [Sample UART Output](#sample-uart-output)
10. [Future Enhancements](#future-enhancements)
11. [Disclaimer](#disclaimer)
12. [Author](#author)
13. [Acknowledgement](#acknowledgement)

## Features

- **Real-Time Temperature Monitoring:** Measures body temperature using an LM35 sensor and LPC2129 ADC.
- **SpO2 Measurement:** Uses the MAX30102 pulse oximeter sensor to acquire red and infrared readings and estimate oxygen saturation.
- **RTC Integration:** Displays real-time date and time information.
- **Temperature-Based Alert System:** Detects temperature conditions exceeding the configured 38°C threshold.
- **LED and Buzzer Indication:** Activates visual and audio alerts during high-temperature conditions.
- **I2C Communication:** Interfaces with the MAX30102 sensor for register configuration and FIFO data acquisition.
- **UART Communication:** Transmits SpO2, temperature, date, time and alert messages to a serial terminal.
- **Modular Embedded C Programming:** Separates peripheral drivers and application-level functionality into individual source files.

## System Architecture

```text
              +----------------------------------+
              |       LPC2129 ARM7 MCU            |
              |                                  |
              |  +----------------------------+  |
              |  |       MAX30102 Sensor      |  |
              |  |       SpO2 Measurement     |  |
              |  |       I2C Communication    |  |
              |  +-------------+--------------+  |
              |                |                 |
              |  +-------------+--------------+  |
              |  |        LM35 Sensor         |  |
              |  |     Temperature Reading    |  |
              |  |       ADC Interface        |  |
              |  +-------------+--------------+  |
              |                |                 |
              |  +-------------+--------------+  |
              |  |          RTC               |  |
              |  |      Date and Time         |  |
              |  +-------------+--------------+  |
              |                |                 |
              |  +-------------+--------------+  |
              |  |     Health Monitoring      |  |
              |  |     and Threshold Logic    |  |
              |  +-------------+--------------+  |
              |                |                 |
              |       +--------+--------+        |
              |       |                 |        |
              |    UART0             GPIO        |
              |       |                 |        |
              +-------|-----------------|--------+
                      |                 |
                 Serial Terminal     LED/Buzzer
```

## Hardware and Software Requirements

### Hardware Components

| Component | Quantity | Purpose |
|---|---:|---|
| LPC2129 ARM7 Microcontroller | 1 | Main controller |
| MAX30102 Sensor | 1 | SpO2 measurement |
| LM35 Temperature Sensor | 1 | Temperature measurement |
| RTC Module | 1 | Date and time monitoring |
| LED | 1 | Visual alert |
| Buzzer | 1 | Audio alert |
| Power Supply | As required | Circuit power |
| Connecting Wires | As required | Hardware connections |

### Software Requirements

| Software / Tool | Purpose |
|---|---|
| Embedded C | Firmware development |
| Keil µVision IDE | Code development and compilation |
| LPC21xx Device Support | ARM7 microcontroller support |
| UART Terminal | Serial monitoring |
| Flash Magic | Firmware programming, if used |

## Communication Protocols

### 1. I2C Communication

Used to interface the MAX30102 sensor with the LPC2129 microcontroller.

- Configures MAX30102 registers.
- Reads red and infrared sensor data.
- Accesses FIFO data.
- Supports sensor initialization and data acquisition.

### 2. UART Communication

Used to transmit the following information to a serial terminal:

- SpO2 readings.
- Temperature readings.
- RTC date and time.
- LED and buzzer status.
- Patient condition and alert messages.

### 3. ADC

The LPC2129 ADC reads the analog output voltage of the LM35 temperature sensor.

The measured ADC value is converted into voltage and then into temperature.

## Pinout and Peripheral Configuration

The following peripherals are used in the system:

| Peripheral | Function | Configuration |
|---|---|---|
| I2C | MAX30102 interface | Sensor register and FIFO communication |
| ADC | LM35 interface | Analog temperature acquisition |
| UART0 | Serial monitoring | 9600 baud |
| RTC | Date and time | Real-time clock interface |
| GPIO | LED indication | Temperature alert |
| GPIO | Buzzer control | High-temperature alert |

*Refer to the source code and hardware connections for the exact LPC2129 pin assignments.*

## Repository Structure

```text
ARM__Project/
│
├── ADC.c
├── Delay_driver.c
├── Header.h
├── I2C_driver.c
├── LM35.c
├── Max30102.c
├── RTC.c
├── SpO2.c
├── Uart_driver.c
└── main.c
```

### Source File Description

| File | Description |
|---|---|
| ADC.c | ADC initialization and analog data acquisition |
| Delay_driver.c | Delay generation functions |
| Header.h | Common declarations and macros |
| I2C_driver.c | I2C communication functions |
| LM35.c | Temperature sensor interfacing |
| Max30102.c | MAX30102 initialization and sensor data acquisition |
| RTC.c | RTC configuration and date/time handling |
| SpO2.c | SpO2 calculation and processing |
| Uart_driver.c | UART initialization and serial transmission |
| main.c | Main application and monitoring logic |

## How It Works

### 1. System Initialization

The LPC2129 initializes the required peripherals:

- UART0
- I2C
- ADC
- RTC
- MAX30102 sensor
- LED and buzzer GPIO pins

### 2. SpO2 Measurement

- The MAX30102 collects red and infrared light readings.
- Sensor data is acquired through I2C communication.
- The collected readings are processed by the SpO2 algorithm.
- The estimated oxygen saturation value is generated.

### 3. Temperature Measurement

- The LM35 generates an analog voltage corresponding to temperature.
- The LPC2129 ADC reads the analog voltage.
- The ADC value is converted into temperature in degrees Celsius.

### 4. RTC Monitoring

The RTC provides the current date and time information for monitoring.

### 5. Health Monitoring Through UART

The measured SpO2, temperature and RTC information are transmitted through UART0 to the serial terminal at 9600 baud.

### 6. Temperature Alert Mechanism

The system compares the measured temperature with the configured threshold of 38°C.

**Normal condition:**
- LED is OFF.
- Buzzer is OFF.
- UART displays the normal temperature status.

**High-temperature condition:**
- LED is ON.
- Buzzer is ON.
- UART transmits a temperature warning message.

## Build and Flash

### Development Environment

1. Open Keil µVision IDE.
2. Create or open the LPC2129 project.
3. Add all the `.c` source files to the project.
4. Include `Header.h` in the project.
5. Configure the target microcontroller and startup code.
6. Build the project and resolve compilation errors.
7. Generate the firmware HEX file.
8. Program the LPC2129 using a compatible flashing tool.
9. Connect the required sensors and peripherals.
10. Open a UART terminal configured for 9600 baud.
11. Observe the sensor readings and alert messages.

## Sample UART Output

### Normal Temperature Condition

```text
spo2:98
RTC condition entered
03:20:00 AM 18|12|26

LED is OFF
BUZZZR is OFF
temperature is NORMAL
Patient is SAFE
temperature:32.50
```

### High Temperature Condition

```text
LED is ON
BUZZZR is ON
temperature is too HIGH
patient is in danger
temperature:39.00
```

*The above readings are illustrative examples and are not guaranteed sensor measurements.*

## Future Enhancements

- Integrate heart rate monitoring.
- Add an LCD or TFT display for local monitoring.
- Implement wireless communication using Wi-Fi or Bluetooth.
- Develop a mobile application for remote monitoring.
- Store patient readings for historical analysis.
- Improve sensor calibration and measurement accuracy.
- Implement additional patient health alerts.

## Disclaimer

This project is developed for educational and embedded systems demonstration purposes. The SpO2 calculation and temperature readings are not clinically validated and should not be used for medical diagnosis or treatment.

## Author

**Aswin TV**

## Acknowledgement

This project demonstrates the practical implementation of ARM7 microcontroller programming, embedded C development, sensor interfacing, ADC, I2C, UART communication and real-time monitoring using the LPC2129 microcontroller.
