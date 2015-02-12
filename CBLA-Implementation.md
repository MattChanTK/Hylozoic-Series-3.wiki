# Requirements

***

## 1. CBLA Explores the state space the Correctly

* Prediction error over time graph
  - Prediction error should decrease over time

* **Best action (over a window of time) vs time graph**
  - The best action should correspond first be unpredictable. 
  - Then, it should focus on places that are easy to learn and continue to explore other places over time.
  - Action in continuous space will be discretized manually
 
* **Action count (over a window of time) vs time graph for each action**
  - The action with the highest count should match the one shown in the "best action vs time" graph

* **The value vs time graph for each action**
  - The change in value should match the "action count vs time" graph (i.e. if an action's value increase from second place to first place, action count for that action should increase as well)
  - The value of action that are easy should be high at first,
  - Then it decrease over time and cross over with the value curve of other action


## 2. Segmentation of State Space

* **Squared sum of deviation of points from the model**
  - For each expert, the sum of difference of all the points from the model will be computed
  - the sum of these computed value should decrease over time 

## 3. Pattern Emerges over time

* Track state and action and observe steady-behaviours
* Compare patterns between steady state to interaction
* Compare patterns in different time window (morning, afternoon, night)

# Adjustable Parameters

* Action Selection Policy
  - epsilon-greedy
  - epsilon-greedy adaptive
  - softmax

* Split threshold - Number of Exemplars
  - constant (tuned for each node)
  - adaptive (as percentage of all exemplar)

* Split threshold - min prediction error
  - constant (tuned for each node)
  - constant (as percentage of range)
  - adaptive (relative to errors in other nodes)

* Reward Calculation - time window, smoothing
  - constant
  - relative to number of previous rewards (increases smoothing and time window over time at some rate)

* Expected Reward (action-value)
  - previous reward
  - average of previous few rewards
  - Reinforcement Comparison (update expected reward with difference from reference reward)
  - Pursuit Method (increment the expected reward of expert with the best reward)

* Expert's Prediction Model
  - linear regression
    - error = different between predicted value and actual value
  - classification
    - error = binary (correct or incorrect)
    - method: k-mean, ensemble SVM, decision tree, neural network

* State-space Segmentation Method



# Schedule