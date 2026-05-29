# Project Summary

## Project Overview

IMU Surface is an I2C-based embedded motion-sensing project using an MPU6050 IMU, Raspberry Pi 4, C/C++, and QNX Neutrino RTOS. The system acquires accelerometer and gyroscope data in real time, converts raw readings into physical units, and displays them on a console for live monitoring.

## Problem Statement

Embedded and robotic applications require accurate motion tracking and orientation monitoring, but common Raspberry Pi and microcontroller IMU systems often depend on non-real-time operating environments, high-level libraries, GUI tools, or cloud dashboards. These approaches can introduce latency, jitter, inconsistent sampling, and limited visibility into low-level I2C register transactions.

## Objectives

- Interface an IMU sensor with Raspberry Pi 4 using I2C.
- Develop a C/C++ program for real-time accelerometer and gyroscope acquisition.
- Display sensor readings on the Raspberry Pi / QNX console.
- Analyze acceleration, rotation, and orientation behavior.
- Build a low-cost platform for robotics, motion tracking, and embedded-system learning.
- Demonstrate stable and accurate data acquisition using IMU-based motion detection.

## Existing System

Existing IMU systems commonly use Arduino, STM32, ESP32, or Raspberry Pi with Linux. These systems are easy to prototype but often hide register-level details behind libraries, run without deterministic timing guarantees, or emphasize GUI/cloud visualization over direct console inspection of raw and scaled sensor values.

## Proposed System

The proposed system connects an MPU6050 IMU to a Raspberry Pi 4 over I2C and runs the acquisition logic on QNX Neutrino RTOS. The Raspberry Pi acts as the I2C master, initializes the sensor registers, reads accelerometer and gyroscope data continuously, converts the readings, and displays them in real time through the console.

## Hardware Specifications

- Raspberry Pi 4 Model B with I2C support.
- MPU6050 IMU module with 3-axis accelerometer and 3-axis gyroscope.
- Bidirectional I2C level shifter for SDA/SCL voltage compatibility.
- 32 GB Class 10 microSD card for the QNX image and application binaries.
- 5 V, 3 A Raspberry Pi power supply.
- USB-to-TTL serial converter, documented as CP2102 or CH340G.
- Breadboard and jumper wires.
- Laptop or host PC for QNX Momentics IDE, serial console, and target access.

## Software Specifications

- QNX Neutrino RTOS on Raspberry Pi 4.
- QNX Software Development Platform 8.
- QNX Momentics IDE 8.
- QCC / QNX C/C++ compiler.
- QNX I2C driver and `/dev/i2c*` device interfaces.
- QNX I2C APIs such as `devctl` and `hw/i2c.h`.
- Standard C and POSIX APIs.
- PuTTY or equivalent serial console tool.
- Balena Etcher for flashing the QNX image.

## Implementation Details

The documented implementation flow is:

1. Wire the MPU6050 to the Raspberry Pi 4 through SDA, SCL, VCC, and GND with level shifting.
2. Boot QNX Neutrino RTOS on the Raspberry Pi 4.
3. Enable/configure the I2C driver and target device interface.
4. Use C/C++ on QNX to open the I2C device node.
5. Initialize the MPU6050 by waking the device and configuring required registers.
6. Continuously read raw accelerometer and gyroscope register blocks.
7. Convert raw values into g-force and degrees per second.
8. Print formatted values to the serial console or terminal.
9. Verify behavior by tilting, rotating, vibrating, and stopping the sensor.

## System Architecture

```text
Power Supply
  |-- Sensor subsystem: MPU6050 + I2C level shifter
  |-- Processing subsystem: Raspberry Pi 4 running QNX RTOS

MPU6050 -> I2C level shifter -> Raspberry Pi 4 -> QNX C/C++ acquisition app
                                                    |
                                                    v
                                      USB-to-TTL / SSH console
                                                    |
                                                    v
                                              Laptop terminal
```

## Results and Discussion

The system successfully interfaced the IMU with Raspberry Pi 4 using I2C and displayed real-time accelerometer and gyroscope readings. Tilting the sensor changed accelerometer X, Y, and Z values, rotation changed gyroscope values, and stationary periods showed values settling toward expected no-motion readings. The documentation reports stable, consistent real-time updates, I2C scan validation, WHO_AM_I register validation, and correct conversion of raw values into physical units.

## Applications

- Robotics and automation.
- Drone and UAV stabilization.
- Wearable motion tracking.
- Vehicle safety and stability systems.
- Virtual reality and gaming.
- Industrial vibration and machine-health monitoring.
- Healthcare movement monitoring and fall detection.
- Navigation and position tracking in GPS-denied environments.

## Future Scope

- Graphical dashboards for live plotting.
- Wireless transmission using Wi-Fi, Bluetooth, or MQTT.
- Machine-learning-based motion classification.
- Robotics and actuator integration.
- Multi-sensor fusion with GPS, magnetometer, or barometer.
- Kalman filtering or other sensor-fusion algorithms.
- User-friendly GUI for calibration and logging.
- Cloud-based storage and analysis.

## References

- Raspberry Pi Foundation documentation.
- InvenSense / TDK MPU6050 datasheet.
- BlackBerry QNX RTOS and QNX Software Development Platform documentation.
- SparkFun Raspberry Pi SPI and I2C tutorial.
- Texas Instruments I2C bus and level-shifting application material.
- Robocraze MPU6050 Raspberry Pi interfacing reference.
- Literature references listed in `Project_report1.docx` and `project_ppt.pdf`.

