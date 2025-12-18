The robot checkup server connects to the robot and displays the status of the sensors.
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

## Movement configuration parameters

---
_Release 0.26.1_
