
```mermaid
flowchart LR

subgraph Env
EnvironmentProc[Environment\nProcess]
Sensors
Actuators
end

subgraph Agent

Actor
Preprocessor
Trainer

subgraph NN[Neural Network]
NNLayers[States\nLayers]
CriticLayer[Critic\nLayer]
ActorLayer[Actor\nLayer]
end

end

Sensors -->|signals| EnvironmentProc

EnvironmentProc -->|state, reward| Trainer
EnvironmentProc -->|state| Preprocessor
EnvironmentProc -->|commands| Actuators

Preprocessor -->|state| NNLayers

Trainer -->|changes| NN

Actor -->|actions| EnvironmentProc
Actor -->|actions| Trainer

NNLayers --> CriticLayer
NNLayers --> ActorLayer

CriticLayer -->|residual\nadvantage\nprediction | Trainer
ActorLayer -->|action\npolicy| Trainer
ActorLayer -->|action\npolicy| Actor
```

## Environment management process

The environment management process receives signals from sensors and translates them into status signals for the agent.

It is the task of this section to aggregate the sensor signals to produce a representation of the state of the system.
In this section, for example, the signals from the proximity sensors are processed to create a two-dimensional spatial map of the obstacles.

It is also the task of this section to transform the actions into commands to be executed to control the robot.

## Preprocessor

The preprocessor has the task of transforming the state signals produced by the environment management process into input signals of the neural network.

The transformation can be for example the normalization of sensor signals or binary values coding (coarse or tiles coding).

The preprocessor available are


### NotProcessor

The implementing class is `org.mmarini.rl.processors.NotProcessor`.

The preprocessor transforms a single input signal into a feature vector, each feature represents the negation of input signal.

E.g.

Let the input signal be made up of a signal a of dimensions 3.

The output signal will therefore be made up of 3 features where the value is 1 if the input is not equal to 0

|  a | out |
|----|-----|
| a0 | !a0 |
| a1 | !a1 |
| a2 | !a1 |

### AndProcessor

The implementing class is `org.mmarini.rl.processors.AndProcessor`.

The preprocessor transforms a set of input signals into a feature vector, each feature represents the intersection of input signal not equals to 0.

The input signals must have the same dimensions

E.g.

Let the input signal be made up of signals a and b of dimensions 3.

The output signal will therefore be made up of 3 features where the value is 1 if all the respective dimension inputs is not equal 0

|  a |  b |    out   |
|----|----|----------|
| a0 | b0 | a0 && b0 |
| a1 | b2 | a1 && b2 |
| a2 | b2 | a1 && b2 |

### DecodeProcessor

The implementing class is `org.mmarini.rl.processors.DecodeProcessor`.

The preprocessor transforms a list of integer input signals into a single decoded input signal
The input signals must have the same shapes.
Each output value dimension contains the unique value of the combination of its input dimensions.

E.g.

Let the input signals consist of two vectors `a` and `b` each of two dimensions with 3 and 2 integer possible values ​​between 0, 2 and 0, 1 respectively.

Each dimension of output signal then has 3 x 2 = 6 possible values between 0 and 5.

| a0 | b0 |      out0     | a1 | b1 |      out1     |
|:--:|:--:|:-------------:|:--:|:--:|:-------------:|
|  0 |  0 | 0 + 3 * 0 = 0 |  1 |  0 | 1 + 3 * 0 = 1 |
|  1 |  1 | 1 + 3 * 1 = 4 |  2 |  1 | 2 + 3 * 1 = 5 |


### FeaturesProcessor

The implementing class is `org.mmarini.rl.processors.FeaturesProcessor`.

The preprocessor transforms a integer input signals into features vector.
Each input dimension value is transformed into features vectors.

E.g.

Let the input signals consist of vector `a` of two dimensions with 3 integer possible values ​​between 0, 2.

Than the output signal is composed of a matrix of 2 x 3 binary values

| a | out | out | out |
|:-:|:---:|:---:|:---:|
| 0 |  1  |  0  |  0  |
| 2 |  0  |  0  |  1  |

### ~~PartitionProcessor~~

The implementing class is `org.mmarini.rl.processors.PartitionProcessor`.

the preprocessor transforms the integer or float input signals into a feature vector, each feature represents the classification for each dimension of the input signals.

E.g.

Let the input signal be made up of two signals a,b of dimensions 2 and 3 respectively.

We want the input signals to be classified into 3 and 4 classes respectivly.

The output signal will therefore be made up of 2 x 3 features for signal a and 3 x 4 features for signal b as follows

| signal | dimension | class |
|:------:|:---------:|:-----:|
|    a   |     0     |   0   |
|    a   |     0     |   1   |
|    a   |     0     |   2   |
|    a   |     1     |   0   |
|    a   |     1     |   1   |
|    a   |     1     |   2   |
|    b   |     0     |   0   |
|    b   |     0     |   1   |
|    b   |     0     |   2   |
|    b   |     0     |   3   |
|    b   |     1     |   0   |
|    b   |     1     |   1   |
|    b   |     1     |   2   |
|    b   |     1     |   3   |
|    b   |     2     |   0   |
|    b   |     2     |   1   |
|    b   |     2     |   2   |
|    b   |     2     |   3   |
### MaskedTilesVectorProcessor

The implementing class is `org.mmarini.rl.processors.MaskedTilesVectorProcessor`.

The preprocessor transforms a contiuous input signal into a tiles binary features vector.
Each dimension of the input signal is individually coded with 4 tiling.
Each coded dimension is then masked by a mask signal.

This processor is used to encode the sectors of the polar map where each dimension contains the distance of the closest obstacle in each sector, all masked by the empty sector signal.

E.g.

Let the input signal be made up of 2 dimensions with values between 0 to 4.

We want the input signal to be coded by 4 tiles.

Each dimension then is coded by 4 * 4 = 16 features. The output signal therefore will be made up of 32 features.

The receptive fields of each dimension are

| Tiling | Tile | Receptive field |
|:------:|:----:|:---------------:|
|    0   |   0  |      0 - 1      |
|    0   |   1  |      1 - 2      |
|    0   |   2  |      2 - 3      |
|    0   |   3  |      3 - 4      |
|    1   |   0  |   0.25 - 1.25   |
|    1   |   1  |   1.25 - 2.25   |
|    1   |   2  |   2.25 - 3.25   |
|    1   |   3  |   3.25 - 4      |
|    2   |   0  |    0.5 - 1.5    |
|    2   |   1  |    1.5 - 2.5    |
|    2   |   2  |    2.5 - 3.5    |
|    2   |   3  |    3.5 - 4      |
|    3   |   0  |   0.75 - 1.75   |
|    3   |   1  |   1.75 - 2.75   |
|    3   |   2  |   2.75 - 3.75   |
|    3   |   3  |   3.75 - 4      |
## Neural network

The main heart of the agent is the neural network that processes the input signals to produce the output signals of the actor/critic TD learning method.

The critic signal is the prediction of the residual advantage of the input state in relation to the reward received.
The signal generated by the network is used to calculate the prediction error and then train the network accordingly.

The other set of values ​​generated represent the policy of actions to be taken.
This policy is nothing more than the distribution of probabilities of random choice of possible actions.

The network consists of a signal processing part and two output layers for two actor/critic signals.

Wheelly is actually using the following architecture

```mermaid
graph TB
L0["canMoveFeatures\nInput(6)"]
L1["distanceFeatures\nInput(864)"]
L2["emptySectors\nInput(24)"]
L3["knownSectors\nInput(24)"]
L4["layer0[0]\nConcat"]
L5["layer0[1]\nDense(128)\ndropOut=0,800"]
L6["layer0\nRelu"]
L7["hidden0[0]\nDense(128)\ndropOut=0,500"]
L8["hidden0[1]\nRelu"]
L9["hidden0\nDense(128)\ndropOut=0,500"]
L10["resnet0[0]\nSum"]
L11["resnet0\nRelu"]
L12["hidden1[0]\nDense(128)\ndropOut=0,500"]
L13["hidden1[1]\nRelu"]
L14["hidden1\nDense(128)\ndropOut=0,500"]
L15["resnet1[0]\nSum"]
L16["resnet1\nRelu"]
L17["direction[0]\nDense(24)"]
L18["direction[1]\nTanh"]
L19["sensorAction[0]\nDense(7)"]
L20["sensorAction[1]\nTanh"]
L21["sensorAction\nSoftmax(0,434)"]
L22["critic[0]\nDense(1)"]
L23["speed[0]\nDense(10)"]
L24["speed[1]\nTanh"]
L25["speed\nSoftmax(0,434)"]
L26["critic[1]\nTanh"]
L27["critic\nLin(0,000, 3,000)"]
L28["direction\nSoftmax(0,434)"]
L17 --> L18
L20 --> L21
L16 --> L22
L6 --> L7
L6 --> L10
L9 --> L10
L12 --> L13
L24 --> L25
L0 --> L4
L3 --> L4
L2 --> L4
L1 --> L4
L26 --> L27
L16 --> L23
L19 --> L20
L18 --> L28
L16 --> L17
L22 --> L26
L13 --> L14
L8 --> L9
L5 --> L6
L11 --> L15
L14 --> L15
L11 --> L12
L7 --> L8
L4 --> L5
L15 --> L16
L10 --> L11
L16 --> L19
L23 --> L24
```


### Actor

The actor has the task of generating the actions randomly with a probability of choice given by the policy.

### Trainer

Finally we have the trainer who, with the reward signals, the critic's predictions, the action policy, the action chosen by the actor, calculates the error used to train the neural network.

---
_Release 0.14.0_
