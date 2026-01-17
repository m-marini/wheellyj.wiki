The batch training process starts from the inference file to reconstruct, with the state signals and actions recorded during an online session, the data for batch learning.

After collected data into `inference.bin` file with RobotExecutor or Wheelly applications runs

```cmd
bin\batchSession inference.bin
```

## CreateDatasets

The application creates training data from the inference file.

The training data are
- `canMoveStates.bin`
- `map.bin`
- `move.bin`
- `rewards.bin`
- `sensor.bin`
- `sensorAction.bin`

and are created in the `TEMP` path.

```
usage: org.mmarini.wheelly.apps.CreateDatasets
       [-h] [-c CONFIG] [-t TEMP] [-v] dataset

Create datasets from inference file.

positional arguments:
  dataset                specify dataset

named arguments:
  -h, --help             show this help message and exit
  -c CONFIG, --config CONFIG
                         specify yaml configuration  file  (default: batch.
                         yml)
  -t TEMP, --temp TEMP   specify the working path file (default: tmp)
  -v, --version          show current version
```

## BatchTraining

```
usage: org.mmarini.wheelly.apps.BatchTraining
       [-h] [-c CONFIG] [-u] [-v] [-w] path

Run a session of batch training.

positional arguments:
  path                   specify dataset path

named arguments:
  -h, --help             show this help message and exit
  -c CONFIG, --config CONFIG
                         specify yaml configuration  file  (default: batch.
                         yml)
  -u, --ui               open performance page (default: false)
  -v, --version          show current version
  -w, --windows          use multiple windows (default: false)
```

---
_Release 0.26.0_
