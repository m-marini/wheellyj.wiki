
The analysis tools are located in `octave` folder.
To collect the kpis the `-k <kpi_folder>` command option is required during agent training.

For information about performance analysis please refer to `docs/Analisys.md` file.

### Agent performance

The octave program `td_report` generates the agent performance report.
The kpi folder and the report folder should be selected.

### Delta weights

The weight changes are ploted with `td_delta_weights.m` octave program.

### Motor theta corrections

The speed of the motors depends on the voltage supplied.
The dependence is non-linear mainly due to static friction.
For this reason, the supplied voltage is a non-linear function of the power signal which corrects for these non-linearities.
The parameters (theta) of this function can be deduced by measuring the speed of the motors with respect to the supplied voltage (see `MotorMeasuring` [wheellino project](https://github.com/m-marini/wheellino).

The Octave `motorMeasureReport.m` application allows you to calculate the theta parameters in speed measurements and than can be transpose in the robot configuration yaml file.

## Run the robot executor

After installed the application run the command:

```bash
java -classpath lib/wheelly-0.5.0.jar org.mmarini.wheelly.apps.RobotExecutor
```

the options are

```bash
> java -classpath lib/wheelly-0.5.0.jar org.mmarini.wheelly.apps.RobotExecutor -h
usage: org.mmarini.wheelly.apps.RobotExecutor
       [-h] [-v] [-r ROBOT] [-a AGENT] [-s] [-t TIME]

Run a session of interaction between robot and environment.

named arguments:
  -h, --help             show this help message and exit
  -v, --version          show current version
  -r ROBOT, --robot ROBOT
                         specify robot  yaml  configuration  file (default:
                         robot.yml)
  -a AGENT, --agent AGENT
                         specify agent  yaml  configuration  file (default:
                         agent.yml)
  -s, --silent           specify  silent  closing   (no   window  messages)
                         (default: false)
  -t TIME, --time TIME   specify number  of  seconds  of  session  duration
                         (default: 43200)
```

---
_Release 0.5.2_

