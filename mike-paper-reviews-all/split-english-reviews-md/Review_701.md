Review 701: A perfect world model can't tell a bad call from bad luck
Mike's daily paper review: 23.11.26, review 701
Counterfactual World Models: JEPAs That Reason About "What If"

A paper by the legendary Yann LeCun on world models, which are just as legendary, and on JEPA, which he invented, is also pretty legendary

A paper by the legendary Yann LeCun on world models that are no less legendary, and on JEPA, which he invented and is also pretty legendary.

The teaser: even if you train the most perfect world model in history on infinite data, it still will not know how to tell a bad decision from plain bad luck.

The reminder: a world model is a model that learns the laws of dynamics of the environment in an abstract representation space (vector and matrix) not in order to reconstruct pixels or build a physics simulator, but to understand how a certain action changes the state of the world in the next step.

But according to the reviewed paper, it has a painful blind spot. The real world is full of hidden disturbances such as an underwater current that sweeps a boat, a gust of wind on a drone or an engine that went out of calibration. Regular world models, whether a joint-embedding predictive architecture (JEPA) or a generative model, learn to predict only the average future over all possible disturbances.

Once you performed an action and saw what really happened, the observed outcome reveals the disturbance that acted on you. But if you now ask a regular model a counterfactual hypothetical question like "where would I have arrived had I turned left in exactly the same current?", it will simply ignore what happened and return the average again. Without such an ability it is very hard to debug failures in production or to do hindsight planning.

The researchers' solution is called residual reuse (Residual reuse), and it does not require retraining or adding parameters. The idea is simple: you turned the boat right, the model predicted you would reach a certain point, but in practice you drifted sideways. The prediction gap, the difference between what happened in reality and what the model expected, measures how much the current just pushed you. Now you want to know what would have happened if you had turned left? You ask the same model where a left turn would take you on average, and add to that prediction exactly the same gap. That is all.

A short peek under the hood:
This trick works because in physics, over a short time step, the action and the disturbance act as separate forces that almost do not interfere. Their effects simply add up. The important architectural decision is where you do this calculation: on raw pixels it fails and produces smears and ghosts, so you run the correction in the embedding space of a frozen encoder like DINOv2 or a decoder like MAE, and preferably even above a Physical readout layer that translates the image into positions and angles.

The numbers are impressive, otherwise it would not be a paper: across simulators of robotic arms, fluids and an underwater vehicle, the percentage of explained variance in the counterfactual prediction jumps from 38-46% to 86-96% (and up to 90-94% in the underwater vehicle with 16x the data). In hindsight planning tasks, the success rate jumps to 35-69% versus only 14-23% for an oracle model that knows the exact simulator but did not see the actual outcome.

So where is the catch?
As usual, there is a distance between a clean simulator and reality: everything was tested only in simulation, and the method currently works only one step ahead because it cannot be chained into a long sequence of actions. The trick also breaks immediately on a sudden collision (like hitting a wall), or when the fault changes the strength of the command itself instead of only pushing from the side. For example a worn engine or braking on ice, what is called a Multiplicative fault. In addition, to squeeze out the maximum accuracy they used a Physical readout layer that required labeled data, so this "free" solution is a bit less free than it sounds at first.

Mike's summary:
If you build robotics, control or reinforcement learning systems based on world models, stop treating the observed outcome only as data for future training. At inference time, the residual from the last step is a cheap and efficient way to correct persistent faults and retries, as long as you remember the physical limits of the trick.

https://arxiv.org/abs/2611.24778
