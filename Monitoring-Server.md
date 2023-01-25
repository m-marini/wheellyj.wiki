
After installed the application run the command:

```bash
java -classpath lib/wheelly-0.5.0.jar org.mmarini.wheelly.apps.MatrixMonitor -r <robot ip address>
```

the options are

```bash
> java -classpath lib/wheelly-0.5.0.jar org.mmarini.wheelly.apps.MatrixMonitor -h
usage: org.mmarini.wheelly.apps.MatrixMonitor
       [-h] [--version] -r ROBOTHOST [-p PORT]

Run a session of interaction between robot and environment.

named arguments:
  -h, --help             show this help message and exit
  --version              show current version
  -r ROBOTHOST, --robotHost ROBOTHOST
                         specify robot host
  -p PORT, --port PORT   specify robot port (default: 22)
```

---
_Release 0.5.2_
