# STM32 Advanced Line Following Robot (LFR)

An STM32-based autonomous Line Following Robot designed and developed using the STM32F103C8T6 microcontroller. The system combines an 11-channel TCRT5000 infrared sensor array, PID-based line tracking, ultrasonic obstacle detection, and real-time OLED monitoring.

The project integrates embedded firmware development, sensor interfacing, motor control, and hardware prototyping into a single robotic platform.

## Project Highlights

- **STM32-Based Control:** STM32F103C8T6 (Blue Pill) as the main processing unit.
- **11-Channel Line Detection:** TCRT5000 infrared sensors for precise line tracking.
- **PID Control:** PID-based algorithm for line position correction and motor speed adjustment.
- **Multiplexer Interface:** 74HC4067 16-channel multiplexer for sensor signal acquisition.
- **Dual Motor Control:** TB6612FNG dual-channel motor driver.
- **Obstacle Detection:** HC-SR04 ultrasonic sensor for detecting obstacles ahead.
- **OLED Interface:** 0.96-inch OLED display for real-time system information and monitoring.
- **Custom Hardware:** Hand-assembled electronics on a veroboard platform.

## Hardware Specifications

| Component | Details |
|---|---|
| Microcontroller | STM32F103C8T6 |
| Development Environment | Arduino IDE |
| Line Sensors | 11 × TCRT5000 |
| Multiplexer | 74HC4067 (16-Channel) |
| Motor Driver | TB6612FNG |
| Obstacle Sensor | HC-SR04 Ultrasonic |
| Display | 0.96-inch OLED |
| Motors | 2 × DC Motors |
| Control Algorithm | PID |
| Hardware Platform | Custom Veroboard |

## System Overview

The robot uses an array of infrared sensors to detect the line and determine its relative position. Sensor signals are interfaced with the STM32 through the 74HC4067 multiplexer.

The microcontroller processes the sensor data and calculates the tracking error. A PID control algorithm uses this error to adjust motor responses through the TB6612FNG motor driver, enabling the robot to follow the designated path.

An HC-SR04 ultrasonic sensor provides obstacle detection capability, while the OLED display presents multiple system parameters during operation.

## Development Tools & Technologies

- Arduino IDE
- STM32 Arduino Core
- Embedded C/C++
- PID Control
- Sensor Interfacing
- Motor Control
- Hardware Prototyping

## Project Gallery

### Robot Overview

![Robot Overview](images/top.jpg)
![Robot Overview](images/side.jpg)
![Robot Overview](images/bottom.jpg)

### IR Sensor Array

![Sensor Array](Images/sensor_array.jpg)

### Hardware Implementation

![Hardware Setup](Images/hardware.jpg)

## Demonstration

**Video Demonstration:** [Watch Project Demo](YOUR_YOUTUBE_LINK_HERE)

## Repository Structure

```text
STM32-Advanced-Line-Follower-Robot/
├── Firmware/
├── Hardware/
├── Images/
├── README.md
└── LICENSE
```

## Future Development

- Encoder-based motor speed feedback.
- Improved obstacle avoidance.
- PID parameter tuning and optimization.
- Custom PCB development.
- Wireless monitoring and configuration.

## Author

**Sazzad Hossain**

Electrical and Electronic Engineering (EEE)  


**Technical Interests:** PCB Design | Embedded Systems | Robotics | Power Electronics

---

*Designed and developed as a practical embedded systems and robotics project.*
