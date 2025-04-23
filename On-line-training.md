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
    InferenceMediator-)+Agent: trainByTrajectory(trajectory)
  end
  InferenceMediator-->>-Environment: return

  Environment-->>-WorldModeller: robot commands

  WorldModeller->>-RobotController: execute(commands)

  deactivate RobotController

  %% parallel training
  Note over Agent: prepare data from trajectory
  Agent->>+Agent: trainBatch(states, actionMasks, rewards)
  loop for each epochs
    Note over Agent: compute actionProb0

    Agent->>+Agent: trainEpoch(states, actionMasks, rewards, actionProb0)
    loop for each mini batch
      Note over Agent: compute mini batch data

      Agent->>+Agent: trainMiniBatch(states, actionMasks, rewards, pi0)
      Agent->>+TDNetwork: train(...)
      TDNetwork-->>-Agent: TDNetwork

      deactivate Agent
    end
    deactivate Agent

  end
  deactivate Agent
  deactivate Agent
```

---
_Release 0.23.0_
