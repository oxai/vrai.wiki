Part of "learning to learn" is learning to explore the space of states and actions in a way that maximizes learning in a wide range of tasks. Curiosity / intrinsic motivation refers to methods of rewarding/encouraging behaviors that may lead to this.

 - Rewarding novelty of states
 - Rewarding diversity of behaviours
 - Rewardgin goals that lead to learning progress.
   - See Oudeyer's work. [[Intrinsically Motivated Goal Exploration Processes]]
   - Schmidhuber's PowerPlay too.

### Idea for Goal-Exploration agent

LSTM that generates "goal latent vectors", which are then transformed both to an objective observation / goal, and an action. The action-reader is trained to produce an action that matches the goal, while the LSTM+goal generator part are trained to maximize, in a continual learning manner, learning progress. 

Give this agent enough learning capacity, and perhaps it could be a good candidate for [Agents that scale to their environment](https://jsuarez5341.github.io/neural-mmo/build/html/ideology.html)

### Implementation of IMGEP

WIP see in `/agent/curiosity`