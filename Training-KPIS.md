## TDAgent

The TDAgent generates the following kpis

| Key             | Values                            |
|-----------------|-----------------------------------|
| s0.*            | the network signals at t0         |
| s1.*            | the network signals at t1         |
| actions.*       | the actions at t0                 |
| reward          | the reward at t0                  |
| terminal        | 1 if s0 is terminal state         |
| avgReward       | the average reward at t0          |
| avgReward1      | the average reward at t1          |
| delta           | the delta value (error) at t0     |
| layers0.*       | the network layer values at t0    |
| layers1.*       | the network layer values at t1    |
| trainedLayers.* | the network layer values at t1    |
| grads0.*        | the network layer gradients at t0 |
| deltas.*        | the network delta layers at t0    |
| trainedParams.* | the trained network parameters    |

## Batch trainer

The batch trainer generates the following kpis

| Key             | Values                            |
|-----------------|-----------------------------------|
| delta           | the delta value (error) at t0     |
| deltaPhase1     | the delta value (error) at phase1 |
| layers0.*       | the network layer values at t0    |
| grads0.*        | the network layer gradients at t0 |
| deltas.*        | the network delta layers at t0    |
| trainedLayers.* | the network layer values at t1    |
| avgReward       | the average reward at t0          |


---
_Release 0.15.0_
