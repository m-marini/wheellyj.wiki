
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

subgraph NN
NNLayers
CriticLayer
ActorLayer
end

end

Sensors -- signals --> EnvironmentProc

EnvironmentProc -- state,reward --> Trainer
EnvironmentProc -- state --> Preprocessor
EnvironmentProc-- commands--> Actuators

Preprocessor -- state --> NNLayers

Trainer -- corrections --> NN

Actor -- actions --> EnvironmentProc
Actor -- actions --> Trainer

NNLayers --> CriticLayer
NNLayers --> ActorLayer

CriticLayer -- advantagePrediction --> Trainer
ActorLayer -- actionsPolicy --> Trainer
ActorLayer -- actionsPolicy --> Actor
```
## Environment management process

The environment management process receives signals from sensors and translates them into status signals for the agent.

It is the task of this section to aggregate the sensor signals to produce a representation of the state of the system.
In this section, for example, the signals from the proximity sensors are processed to create a two-dimensional spatial map of the obstacles.

It is also the task of this section to transform the actions into commands to be executed to control the robot.


## Preprocessor

The preprocessor has the task of transforming the state signals produced by the environment management process into input signals of the neural network.

The transformation can be for example the normalization of sensor signals or binary tile coding.
