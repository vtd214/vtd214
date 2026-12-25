# Vo Tuan Dat

**Mechatronics Engineering student at Eastern International University, Vietnam.**
I build mobile robots from the motor driver up: STM32 firmware, wheel control, sensor calibration and ROS 2.

## Autonomous mobile robot

My main project is a mecanum-wheel AMR. Each layer has its own repository:

| Layer | Repository | What it does |
| --- | --- | --- |
| Robot software | [amr-navigation](https://github.com/vtd214/amr-navigation) | ROS 2 workspace: bringup, LiDAR selection, SLAM, scan safety zones, simulation |
| Motor control | [stm32-mecanum-controller](https://github.com/vtd214/stm32-mecanum-controller) | STM32F401 firmware: four-wheel PID with calibrated feedforward, UART protocol, watchdog |
| Sensor calibration | [IMU_Calibration_BMI088-](https://github.com/vtd214/IMU_Calibration_BMI088-) | Browser tool for BMI088 calibration and Allan deviation analysis |
| Operator display | [TIV-AMR-Status-Display](https://github.com/vtd214/TIV-AMR-Status-Display) | ESP32 touchscreen showing live robot telemetry |

## Earlier work

- [omni-mecanum-ros2](https://github.com/vtd214/omni-mecanum-ros2): ROS 2 node for mecanum kinematics, odometry and serial control
- [STM32F103C8T6-encoder-pid](https://github.com/vtd214/STM32F103C8T6-encoder-pid): closed-loop speed control of a single DC motor
- [Ellipse-Kinematics-Monitoring-System](https://github.com/vtd214/Ellipse-Kinematics-Monitoring-System): desktop visualization of ellipse kinematics

## Tools

**Languages:** C, C++, Python
**Embedded:** STM32 (HAL, CubeMX, CubeIDE), ESP32 (PlatformIO), UART, SPI
**Robotics:** ROS 2 Humble, Cartographer, Gazebo
