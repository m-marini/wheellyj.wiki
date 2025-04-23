```mermaid
sequenceDiagram
  participant RobotController
  participant WorldModeller
  participant Environment
  participant InferenceMediator
  participant Agent
  participant TDNetwork

  activate RobotController
  RobotController->>+WorldModeller: onLatch(RobotStatus)
  WorldModeller->>WorldModeller: update current model
  deactivate WorldModeller

  RobotController->>+WorldModeller: onInference(RobotStatus)
  WorldModeller->>WorldModeller: update model for inference

  WorldModeller->>+Environment: onInference(WorldModel)
  Environment->>Environment: compute state

  Environment->>+InferenceMediator: act(State)

  InferenceMediator->>+Agent: act(State)
  Agent->>Agent: compute input signals

  Agent->>+TDNetwork: forward(signals)
  TDNetwork-->>-Agent: output policy

  Agent->>Agent: choose actions and compute action signals
  Agent-->>-InferenceMediator: action signals

  InferenceMediator-->>-Environment: action signals
  Environment->>Environment: compute robot command and execution results

  Environment->>+InferenceMediator: observe(ExecutionResult)

  InferenceMediator->>+Agent: observe(ExecutionResult)
  Agent->>Agent: compute trajectory
  Agent-->>-InferenceMediator: trajectory

  opt ready to train
    InferenceMediator-)+Agent: trainByTrajectory
  end
  InferenceMediator-->>-Environment: return

  Environment-->>-WorldModeller: robot commands

  WorldModeller->>-RobotController: execute(commands)

  deactivate RobotController

  %% parallel training
  loop for each epochs
    loop for each mini batch
      Agent->>+TDNetwork: train
      TDNetwork-->>-Agent: TDNetwork
    end
  end
  deactivate Agent
```

---
_Release 0.23.0_
