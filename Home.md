Wheelly is a wheels' robot.

It consists of

- Chassis with two lateral wheels driven by 2 x DC motors and a free wheel.
- 2 x IR speed sensors for the wheels
- Motor controller board L298N
- 12V DC rechargable Li battery
- Step down DC-DC 12V-5V converter
- Power supply module 3.3V
- MPU6050 gyroscope module
- SG90 Microservo
- SR04 Ultrasonic proximity sensor
- LCD display
- 6 x microswitch contact sensors
- ESP32 Camera
- ESP32 main controller board

The ESP32 controller is driving all the units to allow the robot to collect the sensor data, compute the position relative the initial state, drive the proximity sensor direction, drive the robot for a specific direction and speed by feeding back from gyroscpe and speed sensors and comunicate with remote server via wifi sending status and receiving commands.
The ESP32 camera is connected via WiFi to the qrcode proxy application which scans the camera for recognition of QR code signals.

The code of ESP32 controller is at [Wheellino project](https://github.com/m-marini/wheellino).

The wiki of ESP32 controller is at [Wheellino wiki](https://github.com/m-marini/wheellino/wiki).

The code of proxy camera is at [Wheellycam](https://github.com/m-marini/wheellycam).

---
_Release 0.18.0_
