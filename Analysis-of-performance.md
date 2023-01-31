
Weelly application can produce the kpis of training session by 
setting `-k <path>` command line option.

```
java org.mmarini.wheelly.app.Wheelly -k <path>
```
## Agent performance report

The octave program `td_report` generates the agent performance report. The kpi folder and the report folder should be selected.

The report is a markdown document with linked the charts of performance.
It describes the trend of the characteristic parameters of the behavior of the robot and of the neural network.

For each parameter a summary table is shown with the number of measured steps, average value, standard deviation, minimum, median, maximum, the type of trend (linear or exponential) and the start / end values ​​of the trend.
As well a table with the distribution of values ​​is shown.

Following are the diagram of values ​​over time and the histogram of values.

### Reward

The main indicator of an agent's performance is the reward.
The agent's goal is to maximize average rewards over the long time.

__A decreasing trend indicates that the agent does not find the optimal solution and is behaving worse and worse.
Possible causes of this behavior are the incorrect learning rate `criticAlpha` and` policyAlpha` parameters or the `lambda` parameter of the temporal difference.__

### Discount rewards

### Policy statistics

The report plots the maximum probability of actions during the training session.

- Direction max probability
- Speed max probability
- Sensor direction max probability

If agent discover a deterministic best behavior the max probability should increase to the max value.

The max value depends on the final softmax layer temperature $T$ and the number of possible values $n$.

$P(max) = \frac{e^{\frac{1}{T}}}{e^{\frac{1}{T}}+(n-1)e^{-\frac{1}{T}}}$

$T = \frac{2}{\log(\frac{P(max)(n-1)}{1 - P(max)})}$

The ratio between the maximum and minimun probability is

$\frac{P(max)}{P(min)} = e^{\frac{2}{T}}$

__Gradually lower values ​​indicate instead that the agent has not found a deterministic behavior that maximizes the reward and therefore randomly selects the actions.__

### Correction factor $\delta_i$

The other parameter ploted by octave program is the `delta` correction factor.

- Delta direction probability
- Delta speed probability
- Delta sensor direction probability

During training, the agent calculates the `delta` correction value by analyzing the reward received and the reward expected by the critic or the difference of residual advantage between the state before and after the action performed.

The `delta` is used to modify the parameters of the network (the weights of the connections), reinforcing or weakening the action performed if the reward is greater or less than expected.

The `delta` factor indicates how much the agent is correcting the neural networks, so a __large `delta` value indicates that the agent is still looking for the best behavior, while a small value indicates that the agent has found a solution and is refining it__.


### Advantage residual estimation (critic)

The report plots the estimation of advantage residual value by the critic agent.

The critic's goal is to find the behavior that maximizes this value.

__A decreasing trend in value indicates that none of the behaviors implemented resulted in improvements in rewards__.

### Delta Advantage residual estimation (critic)

### Avg Rewards

### Direction gradient

### Speed gradient

### Sensor direction gradient

---
_Release 0.6.0_
