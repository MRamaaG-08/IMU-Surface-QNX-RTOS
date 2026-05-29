# IMU Surface QNX RTOS

Real-time IMU data acquisition on Raspberry Pi 4 using an MPU6050 sensor, I2C communication, C/C++, and QNX Neutrino RTOS.

## Project Description

IMU Surface is an embedded systems project that interfaces an MPU6050 inertial measurement unit with a Raspberry Pi 4 over the I2C bus. A C/C++ application running on QNX Neutrino RTOS initializes the sensor, reads raw accelerometer and gyroscope registers, converts the readings into physical units, and streams the values to a console in real time.

The project focuses on deterministic motion-data acquisition and console-level visualization rather than GUI or cloud-first monitoring. It is intended as a compact, low-cost platform for studying IMU behavior, embedded communication, register-level sensor access, and real-time operating system behavior on Raspberry Pi hardware.

## Features

- MPU6050 IMU interfacing over I2C using Raspberry Pi 4 as the bus master.
- Real-time acquisition of 3-axis accelerometer and 3-axis gyroscope data.
- Register-level sensor initialization and data reads from a C/C++ QNX application.
- Conversion of raw IMU samples into acceleration in g and angular velocity in degrees per second.
- Console-based visualization through Raspberry Pi serial output using a USB-to-TTL converter or terminal access.
- QNX Neutrino RTOS environment for predictable scheduling, low-latency acquisition, and consistent sampling behavior.
- Hardware validation through I2C device scanning and WHO_AM_I register reads.

## Hardware Requirements

| Component | Specification / Role |
| --- | --- |
| Raspberry Pi 4 Model B | Main processing unit, Broadcom BCM2711 quad-core Cortex-A72, I2C master, QNX target |
| MPU6050 IMU module | 3-axis accelerometer and 3-axis gyroscope, I2C output |
| I2C level shifter | Bidirectional SDA/SCL voltage-level conversion between Raspberry Pi and IMU module |
| MicroSD card | 32 GB Class 10 card for QNX image and application binaries |
| Raspberry Pi 4 power supply | 5 V, 3 A USB-C supply for stable continuous operation |
| USB-to-TTL serial converter | CP2102 or CH340G-based serial console access and debugging |
| Breadboard and jumper wires | Prototype wiring for VCC, GND, SDA, SCL, UART TX/RX |
| Laptop / host PC | QNX development host, serial console, and Momentics IDE access |

## Software Requirements

- QNX Neutrino RTOS running on Raspberry Pi 4.
- QNX Software Development Platform 8.
- QNX Momentics IDE 8 for project creation, cross-compilation, deployment, and debugging.
- QCC / QNX C/C++ compiler toolchain.
- QNX I2C driver and `/dev/i2c*` device nodes.
- QNX I2C device-control APIs such as `devctl` and `hw/i2c.h`.
- Standard C / POSIX APIs for file I/O, timing, conversion, and console output.
- PuTTY or an equivalent serial terminal for target console access.
- Balena Etcher for flashing the QNX image to the microSD card, as described in the setup document.

## System Architecture Overview

```text
MPU6050 IMU
  |  SDA / SCL
  v
I2C Level Shifter
  |  I2C bus
  v
Raspberry Pi 4 running QNX Neutrino RTOS
  |  C/C++ acquisition application
  |  register init, read, scale, format
  v
USB-to-TTL Serial Console / SSH
  |
  v
Laptop terminal display
```

The sensor subsystem measures acceleration and angular velocity along three axes. The Raspberry Pi 4 acts as the I2C master and runs the QNX application that initializes the MPU6050, performs repeated register reads, scales raw values, and prints formatted samples to the console.

## Working Principle

1. The MPU6050 is connected to the Raspberry Pi 4 through SDA, SCL, VCC, and GND, with an I2C level shifter used for voltage compatibility.
2. QNX Neutrino RTOS is booted on the Raspberry Pi 4 from the microSD card.
3. The QNX I2C interface is enabled through the target configuration and driver setup.
4. The C/C++ application opens the I2C device node, addresses the MPU6050, wakes the sensor, and configures the required registers.
5. The acquisition loop continuously reads accelerometer and gyroscope data blocks from the sensor registers.
6. Raw binary readings are converted into acceleration and angular-velocity units.
7. The processed values are displayed on the Raspberry Pi console in real time.
8. Tilting, rotating, vibrating, or shaking the IMU changes the printed values, validating end-to-end sensing and processing.

## Results Summary

The documentation reports successful real-time IMU acquisition and console visualization on Raspberry Pi 4 using QNX RTOS. The I2C connection was validated through an I2C device scan and a WHO_AM_I register read.

Observed results include:

- Flat stationary sensor: accelerometer values near X=0, Y=0, Z=+1 g and gyroscope values near zero.
- Forward or sideways tilt: acceleration redistributed across X, Y, and Z axes.
- Manual rotation: gyroscope values changed according to angular motion.
- Sudden shake or fast rotation: accelerometer and gyroscope values showed sharp dynamic peaks.
- Stationary state after movement: values settled back toward expected no-motion readings.
- Error handling case: console reports failure when the accelerometer/gyroscope block cannot be read.

See [results/sample_output.txt](results/sample_output.txt) for documented sample output cases.

## Applications

- Robotics navigation, balancing, gesture control, and path correction.
- Drone and UAV roll, pitch, yaw, and stabilization support.
- Industrial vibration monitoring and machine-health analysis.
- Vehicle safety systems, stability control, and crash-detection research.
- Wearable motion sensing, fitness tracking, and fall detection.
- Virtual reality, gaming, and motion-controlled interfaces.
- GPS-denied indoor navigation and real-time position/orientation experimentation.
- Embedded systems education focused on I2C, IMU registers, and RTOS behavior.

## Future Enhancements

- Real-time plotting dashboards for acceleration, gyroscope, and orientation data.
- Wireless transmission over Wi-Fi, Bluetooth, or MQTT.
- Data logging for long-term motion analysis.
- Machine-learning-based motion classification and abnormal movement detection.
- Integration with robotic actuators, motor controllers, or autonomous platforms.
- Multi-sensor fusion using GPS, magnetometer, barometer, and filtering methods such as Kalman filtering.
- Desktop or mobile GUI for calibration, monitoring, and analysis.
- Cloud storage for long-term remote access and large-scale analytics.

## Repository Layout

```text
IMU-Surface-QNX-RTOS/
|-- README.md
|-- LICENSE
|-- CONTRIBUTING.md
|-- .gitignore
|-- docs/
|-- src/
|-- results/
`-- .github/
```

## Authors

- Madhumitha K - 1NH23EC094
- M Ramaa Gayatri - 1NH23EC095

Guided by: TVS Adinarayana, Senior Assistant Professor, Department of ECE, New Horizon College of Engineering, Bengaluru.

## References

- Raspberry Pi Foundation, Raspberry Pi 4 Model B product documentation.
- InvenSense / TDK, MPU-6000 and MPU-6050 Product Specification.
- BlackBerry QNX, QNX RTOS and QNX Software Development Platform documentation.
- Texas Instruments, I2C bus specification and level-shifting application material.
- SparkFun Electronics, Raspberry Pi SPI and I2C tutorial.
- Robocraze, MPU6050 accelerometer interfacing with Raspberry Pi.
- Morakchi et al., real-time Raspberry Pi data acquisition work referenced in the supplied report.
- Raspberry Pi based inertial sensor data processing work referenced in the supplied report.

