
### Learing rate `criticAlpha` $\alpha_c$

The `criticAlpha` parameter controls the amount of changes in the agent's critical neural network.
The critic estimates the agent's behaviors by predicting the residual advantage value of an environmental state.

__A small value of `criticAlpha` produces small changes on the neural network and can converge towards the optimal solution, but requires a large number of steps increasing the learning time.__

On the other hand, __a great value produces great changes by reducing the number of steps required to find the optimal solution but may fail to converge because it cannot modify the network in a fine way.__

A wrong prediction causes bad `delta` correction values and wrong behaviors.

### Learing rate `policyAlpha` $\alpha_p$

The `policyAlpha` parameter controls the amount of changes in the agent actor's neural network.
The actor estimates the probability distributions of the actions to be performed in a given environmental state.

The changes are proportional to `policyAlpha`, __a small value produces small changes and can converge towards optimal solutions, but requires many steps increasing the training time; a large value produces large changes by reducing the number of steps but may not converge towards a solution__.

### Temporal difference parameter `lambda` $TD(\lambda)$

The `lambda` parameter modulates the decay of the eligibility traces.
Eligibility traces track network changes over time allowing weighted corrections to past effects.
They somehow simulate the Hebb effect of neuronal synapses.


A zero value of `lambda` generates the effects of the TD(0) algorithm so only immediate effects are used to correct the network.
A value of 1 generates the effect of the Montecarlo algorithm with averaged effects over infinite time.
In practice, values ​​lower than 1 are used.

__Too high values weighs more on past events, obscuring the short-term effects.__


## Policy `delta_pi` $|\Delta\pi(a)|$

The `td policy delta.m` octave program plots the maximum change in the probability of actions, i.e. the difference of probability between before and after the training.

This value indicates how much the agent's action strategy has changed.

__Low values indicate small variations in the strategy__.
This may be due to reaching an optimal solution or too low `policyAlpha` learning parameter value.

## Dynamic analysis


The analysis of the dynamics of learning takes in to account how the agent's indicators and policy vary over time.

Training an agent occurs with a cycle of interactions between environment and agent.
At first the agent has no knowledge of decision making to learn and thus generates random actions.

The rewards received which naturally depend on the actions taken by the agent can be positive, negative or null.

The agent changes its behavior by strengthening the actions that produce positive rewards and weaken the actions that produce negative rewards.

As the training progresses the agent should then select the actions that produce positive rewards and therefore the discount return should increase.

A first indicator of the dynamics of learning can be the distribution of the discount rewards in the training interval.

__The median of the discount return tells us, for example, the threshold for which the agent has received a discount rewards lower and higher than this threshold for the same time.__

The `td dyna.m` octave program plots the discount rewards and the distribution of discount rewards.

The time intervals in which the discount return exceeds a certain threshold can also be interesting.

The time elapsed from the start of training and the first time the discount return exceeds a certain threshold can give an indication of the learning rate.

But exceeding the threshold cannot alone be considered an indicator of improvement, it could in fact be a completely random or temporary fact.
It is therefore also necessary to analyze the time in which the average rewrds remains above the threshold and the frequency with which it exceeds such threshold.

---
_Release 0.3.1_
