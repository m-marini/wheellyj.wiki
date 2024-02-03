
```mermaid
flowchart LR
Sensors
Environment
Preprocessor
NNLayers
CriticLayer
ActorLayer
Trainer

Sensors -- signals --> Environment
Environment -- signals --> Preprocessor
Environment -- reward --> Trainer
Preprocessor -- states --> NNLayers
subgraph NN
NNLayers --> CriticLayer
NNLayers --> ActorLayer
end
CriticLayer -- advantagePrediction --> Trainer
ActorLayer -- actionsPolicy --> TDAgent
ActorLayer -- actionsPolicy --> Trainer
TDAgent -- actions -->Environment
Trainer -- corrections --> NN
Environment -- actions --> Actuators

```