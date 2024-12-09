The TD environment manages the interaction between the robot controller and the TD agent

In particular it transforms the signals of the robot controller into signals for the TD agent and the actions of the TDAgent into actions for the robot controller.

The environment also generates the reward based on the objective you set.

## PolarRobotEnv

The polar environment are implemented by `org.mmarini.wheelly.envs.PolarRobotEnv` class.

The signals generated are:

### sensor

The relative direction of sensor in degrees as single float value of degrees from -90 to 90 DEG

### distance

The distance of echo signal as single float value of meters from 0 to 10 m

### canMoveStates

The flag of move ability as single integer (0, 5) value 

| Value | Descr |
|------:|-------|
|     0 | Cannot move anywhere with front contact |
|     1 | Can move backward with front contact |
|     2 | Can move forward with front contact |
|     3 | Can move anywhere |
|     4 | Cannot move anywhere without front contact |
|     5 | Can move backward without front contact |

### sectorStates

The sector flag as `n` integer values one for each sector of the polar map

| Value | Descr |
|------:|-------|
|     0 | Unknown: no scans for that sector |
|     1 | Empty: scans without any signal |
|     2 | Hindered: scans with echo signal but no QR code recognized by camera |
|     3 | Labeled: scans with echo signal and QR code recognized by camera |

### sectorDistances

The distance in meters of the hindered or labeled sectors known as `n` float values ​​from 0 to maximum distance of radar echo
One for each sector of the polar map

### move action

The motion action code encodes the movement of the robot, encodes two basic actions: speed and direction change.
In total there are # speeds x # of directions.

E.g.
5 speed x 8 directions (45 DEG step)

| Code | Speed | Direction |
|------|-------|-----------|
|   0  |       |           |
|   1  |       |           |
|   2  |       |           |
|   3  |       |           |
|   4  |       |           |
|   5  |       |           |
|   6  |       |           |
|   7  |       |           |
|   8  |       |           |
|   9  |       |           |
|  10  |       |           |
|  11  |       |           |
|  12  |       |           |
|  13  |       |           |
|  14  |       |           |
|  15  |       |           |
|  16  |       |           |
|  17  |       |           |
|  18  |       |           |
|  19  |       |           |
|  20  |       |           |
|  21  |       |           |
|  22  |       |           |
|  23  |       |           |
|  24  |       |           |
|  25  |       |           |
|  26  |       |           |
|  27  |       |           |
|  28  |       |           |
|  29  |       |           |
|  30  |       |           |
|  31  |       |           |
|  32  |       |           |
|  33  |       |           |
|  34  |       |           |
|  35  |       |           |
|  36  |       |           |
|  37  |       |           |
|  38  |       |           |
|  39  |       |           |

---
_Release 0.19.0_
