Wheelly is a wheels' robot.

It consists of

- Chassis with two lateral wheels driven by two DC motors and a free wheel.
- 2 IR speed sensors for the wheels
- Motor controller board
- 12V DC rechargeable Li battery
- Step down DC-DC 12V-5V converter
- Power supply module 5/3.6 V
- MPU6050 gyroscope module
- ESP8266 Wifi module
- SG90 Micro-servo
- SR04 Ultrasonic proximity sensor
- 8 contact micro-switch contact sensors
- Arduino UNO main controller board

The Ardunio controller is driving all the units to allow the robot to collect the sensor data, compute the position relative the initial state, drive the proximity sensor direction, drive the robot for a specific direction and speed by feeding back from gyroscope and speed sensors and communicate with remote server via Wi-Fi sending status and receiving commands.

The code of Arduino controller is at [Wheellino project](https://github.com/m-marini/wheellino).

---
_Release 0.8.1_
