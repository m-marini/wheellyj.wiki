The `WheellyMeasures` java application runs a sets of random test to measure the physics of robot.

Its usege is
```
usage: org.mmarini.wheelly.apps.WheellyMeasures
       [-h] [-v] [-s SERVER] [-p PORT] [-o OUTPUT] [-i IDLE]
       [-x MAXPOWER] number duration

Run a session of measure tests.

positional arguments:
  number                 specify the number of tests
  duration               specify the single test duration (ms)

named arguments:
  -h, --help             show this help message and exit
  -v, --version          show current version
  -s SERVER, --server SERVER
                         specify robot server name  or ip address (default:
                         wheelly)
  -p PORT, --port PORT   specify robot server name  or ip address (default:
                         22)
  -o OUTPUT, --output OUTPUT
                         specify output files prefix (default: measures)
  -i IDLE, --idle IDLE   specify   idle   interval   between   tests   (ms)
                         (default: 1000)
  -x MAXPOWER, --maxPower MAXPOWER
                         specify   idle   interval   between   tests   (ms)
                         (default: 255)
```
