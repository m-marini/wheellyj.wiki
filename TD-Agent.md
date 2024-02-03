
```mermaid
flowchart LR

subgraph Env
EnvironmentProc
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
EnvironmentProc-- actions --> Actuators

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