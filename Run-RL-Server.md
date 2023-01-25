# Run Reinforcement Learing Server

After installed the application run the command:

```bash
java -classpath lib/wheelly-0.5.0.jar org.mmarini.wheelly.apps.Wheelly
```

the options are

```bash
> java -classpath lib/wheelly-0.5.0.jar org.mmarini.wheelly.apps.Wheelly -h
usage: org.mmarini.wheelly.apps.Wheelly
       [-h] [-v] [-r ROBOT] [-e ENV] [-a AGENT] [-k KPIS] [-l LABELS]
       [-s] [-t TIME]

Run a session of interaction between robot and environment.

named arguments:
  -h, --help             show this help message and exit
  -v, --version          show current version
  -r ROBOT, --robot ROBOT
                         specify robot  yaml  configuration  file (default:
                         robot.yml)
  -e ENV, --env ENV      specify  environment   yaml   configuration   file
                         (default: env.yml)
  -a AGENT, --agent AGENT
                         specify agent  yaml  configuration  file (default:
                         agent.yml)
  -k KPIS, --kpis KPIS   specify kpis path (default: )
  -l LABELS, --labels LABELS
                         specify kpi labels  comma  separated  (all for all
                         kpi) (default: )
  -s, --silent           specify  silent  closing   (no   window  messages)
                         (default: false)
  -t TIME, --time TIME   specify number  of  seconds  of  session  duration
                         (default: 43200)
```

### Run roboto monitor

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
