## TDAgent

The TDAgent generates the following kpis at each step

| Key             | Values                         |
|-----------------|--------------------------------|
| s0.*            | the network signals            |
| actions.*       | the actions                    |
| reward          | the reward                     |

At each training mini-batch step

| Key              | Values                    |
|------------------|---------------------------|
| delta            | the delta value (error)   |
| avgReward        | the average reward        |
| trainingLayers.* | the training layer values |
| trainedLayers.*  | the trained layer values  |
| actionMasks.*    | the action masks          |
| grads.*          | the output gradients      |

Missing

| Key              | Values                    |
|------------------|---------------------------|
| s1.*            | the network signals at t1         |
| terminal        | 1 if s0 is terminal state         |
| avgReward1      | the average reward at t1          |
| layers0.*       | the prediction layer values t0 |
| layers1.*       | the network layer values at t1    |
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
_Release 0.17.0_
