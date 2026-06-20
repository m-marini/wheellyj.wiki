Wheelly is a wheeled mobile robot.

## Overview

It consists of

- Chassis with two lateral wheels driven by 2 DC motors and a free wheel
- 2 IR speed sensors for wheel odometry
- L298N motor driver board
- 12V rechargeable Li-ion battery
- 5V rechargeable Li-ion battery
- 3.3V power supply module
- MPU6050 gyroscope module
- SG90 micro servo
- 2 VL53L0X LiDAR sensors
- LCD display
- 6 microswitch contact sensors
- ESP32-CAM module
- ESP32 main controller board

## System Architecture

The ESP32 controller manages all sensors and actuators to:

- Collect sensor data
- Estimate robot position relative to the initial state
- Control LiDAR scanning direction
- Drive motors with feedback from gyroscope and speed sensors
- Communicate via WiFi using [MQTT](https://it.wikipedia.org/wiki/MQTT) ([Mosquitto broker](https://mosquitto.org/))
- Send status updates and receive commands

The ESP32 camera module also connects via WiFi to the MQTT server.

## Related Projects

- ESP32 controller code: [Wheellino project](https://github.com/m-marini/wheellino)
- ESP32 controller wiki: [Wheellino wiki](https://github.com/m-marini/wheellino/wiki)
- Camera proxy code: [Wheellycam](https://github.com/m-marini/wheellycam)

## Release

Current version: 0.26.0



The ESP32 controller controls all components to allow the robot to collect the sensor data, compute the position relative to the initial state, control / rotate LiDAR, drive the robot for a specific direction and speed by feeding back from gyroscpe and speed sensors and comunicate via WiFi to a [MQTT](https://it.wikipedia.org/wiki/MQTT) server ([mosquito](https://mosquitto.org/)) sending status and receiving commands.
Similarly, the ESP32 camera is connected via WiFi to the MQTT server.

The code of ESP32 controller is at [Wheellino project](https://github.com/m-marini/wheellino).

The wiki of ESP32 controller is at [Wheellino wiki](https://github.com/m-marini/wheellino/wiki).

The code of proxy camera is at [Wheellycam](https://github.com/m-marini/wheellycam).

---
_Release 0.26.0_
