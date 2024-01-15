After installed the application run the command:

```bash
java -classpath lib/wheelly-0.12.1.jar org.mmarini.wheelly.apps.Wheelly
```

the options are

```bash
> java -classpath lib/wheelly-0.12.1.jar org.mmarini.wheelly.apps.Wheelly -h
usage: org.mmarini.wheelly.apps.Wheelly
       [-h] [-v] [-c CONFIG] [-k KPIS] [-l LABELS] [-s]
       [-t LOCALTIME] [-d DUMP]

Run a session of interaction between robot and environment.

named arguments:
  -h, --help             show this help message and exit
  -v, --version          show current version
  -c CONFIG, --config CONFIG
                         specify yaml configuration file (default: wheelly.
                         yml)
  -k KPIS, --kpis KPIS   specify kpis path (default: )
  -l LABELS, --labels LABELS
                         specify kpi labels  comma  separated  (all for all
                         kpi) (default: )
  -s, --silent           specify  silent  closing   (no   window  messages)
                         (default: false)
  -t LOCALTIME, --localTime LOCALTIME
                         specify number  of  seconds  of  session  duration
                         (default: 43200)
  -d DUMP, --dump DUMP   specify dump signal file
```

---
_Release 0.12.1_
