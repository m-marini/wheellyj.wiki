```mermaid
sequenceDiagram
  actor BatchTraining
  participant BatchTrainer
  participant Agent
  participant TDNetwork

  BatchTraining->>+BatchTrainer:validate(File)
  Note right of BatchTrainer: validate signal, reward, action files

  BatchTraining->>BatchTrainer:prepare()
  Note right of BatchTrainer: write action mask file

  BatchTraining->>BatchTrainer:train()
  BatchTrainer->>BatchTrainer: createActionProbabilities()
  loop for each epoch
    loop for each mini batch
    Note right of BatchTrainer: prepare mini batch data by reading datasets
      BatchTrainer->>+Agent: trainMiniBatch(states, actionMasks, rewards, actionProb0)

      Agent->>+TDNetwork: forward(state0)
      Note over Agent,TDNetwork: compute differential<br/>value function prediction 
      TDNetwork-->>-Agent: network state

      Agent->>+TDNetwork: forward(state0)
      Note over Agent, TDNetwork: forward pass for training
      TDNetwork-->>-Agent: network state
    
      Agent->>Agent:computeAdvantage(rewards, avgRewards, vPrediction)
      Agent->>Agent:policy(result0)
      Agent->>Agent:optimizerGrad(pi, actionMasks, actionProb0, adv)
      Note over Agent:Computes output gradients for network (merges critic and policy grads)

      Agent->>+TDNetwork:train(...)
      TDNetwork-->>-Agent: trained network

      deactivate Agent
    end
  end
  deactivate BatchTrainer
```

---
_Release 0.23.0_
