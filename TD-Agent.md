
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

### PartitionProcessor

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

### Actor

The actor has the task of generating the actions randomly with a probability of choice given by the policy.

### Trainer

Finally we have the trainer who, with the reward signals, the critic's predictions, the action policy, the action chosen by the actor, calculates the error used to train the neural network.

---
_Release 0.14.0_
