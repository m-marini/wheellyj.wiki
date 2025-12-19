The robot checkup connects to the robot and displays the status of the sensors.
It is possible to perform checks on sensor scanning, on-site rotation, and forward and backward movement.

The application can be used to tune the movement configuration parameters.

## Run

After installed the application run the command:

```bash
java -classpath lib/wheelly-0.12.1.jar org.mmarini.wheelly.apps.RobotCheckup
```

the options are

```bash
usage: org.mmarini.wheelly.apps.RobotCheckUp
       [-h] [--version] [-c CONFIG] [-v]

Run manual control robot.

named arguments:
  -h, --help             show this help message and exit
  --version              show the current version
  -c CONFIG, --config CONFIG
                         specify  the  yaml  configuration  file  (default:
                         checkup.yml)
  -v, --verbose          print verbose output (default: false)
```

## Movement disorder

### The robot rotates too fast

This may be caused by excessive rotation speed, so it is necessary to reduce the maximum rotation speed.


### The robot moves imprecisely, oscillating around the desired direction.

This may be caused by incorrect control of the movement parameters.

Check the motor power thresholds:
- `p0` is the theoretical power needed to allow the motor to stop due to friction.
- `p1` is the theoretical power needed to allow the motor to start up, overcoming friction.
- `px` is the theoretical power needed to run the motor at speed of 120 pps.

Values ​​that are too high result in the inability to stop movement or sudden jerks at the start.

Values ​​that are too low, on the other hand, result in the inability to initiate movement due to friction or in stopping movement prematurely.

Check the `ax` anti-slip coefficient.
It controls the acceleration of the motors.
- A value of 1 corresponds to an acceleration of 1 power unit per second
- A value of 1000 corresponds to an acceleration of 1000 power units per second

Values ​​that are too low make the control system less responsive.
Values ​​that are too high can create excessive acceleration, resulting in wheel slip.

Values ​​that are too low make the control system less responsive.

Values ​​that are too high can cause excessive acceleration, resulting in wheel slip.

`alpha` is the theoretical power coefficient.
- A value of 0 corresponds to no application of theoretical power.
- A value of 100 corresponds to the application of full theoretical power.

`mu` is the feedback coefficient.
It controls the power acceleration to counteract the difference between the requested and actual speed.
A value of 0 corresponds to no acceleration.
A value of 1000 corresponds to an acceleration of 1 power unit per pps per second.

Values ​​that are too low make power correction impossible if the speed is incorrect.
Values ​​that are too high make power correction unstable, generating speed oscillations.

---
_Release 0.26.1_
