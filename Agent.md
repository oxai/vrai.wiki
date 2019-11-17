[edit me]

_Fundamentals_

Sutton and Barto http://incompleteideas.net/book/the-book.html

[Introduction to reinforcement learning (David Silver)](https://www.youtube.com/watch?v=2pWv7GOvuf0&list=PLqYmG7hTraZDM-OYHWgPebj2MfCFzFObQ)

https://spinningup.openai.com/en/latest/

Algorithms: Q-learning, Actor-critic (AC3), PPO, TRPO, IMPALA, evolutionary algorithms (Evolution strategies).

[[RL software]]

_Newer ideas_

[RI Seminar : Pieter Abbeel : Deep Learning for Robotics](https://www.youtube.com/watch?v=WGza-jN4CZs)

## Meta-learning

(aka "learning to learn")

### [[Memory]]

Put prior knowledge on: 
- **Recurrent activations** (fastest time-scale usually). use an RNN (LSTM/GRU), to learn to adapt to a new environment (without having to observe it almost fully, i.e. requiring much fewer observations than standard from-scratch RL, thus why this is also called few-shot RL). E.g.: 
  - [Learning to solve a simple bandits task](https://www.biorxiv.org/content/10.1101/295964v2)
  - [Learning a to imitate from a single demonstration](https://youtu.be/WGza-jN4CZs?t=2787) ([paper](https://papers.nips.cc/paper/6709-one-shot-imitation-learning))
- **Model parameters** (which may beupdated at different time-scales).
  - Fixed parameters. E.g. transfer / representation learning.
  - Loss parameters. E.g. adversarial discriminators
  - Initialization. (i.e. parameters to be *adapted*). E.g.: 
    - MAML (Chelsea Finn)
    - MAML where training loss and validation loss aren't the same - [vid](https://youtu.be/WGza-jN4CZs?t=3235)
      - Hecc, learn the training loss as well - [vid](https://youtu.be/WGza-jN4CZs?t=3357). At this point we are learning the loss and the initalization, we may as well learn the whole algorithm xD, a general weight updater. Tho perhaps encoding learning algo like loss is good inductive prior?
  - Other learning-algorithm hyperparameters
- **Simulator**. Learn a model from your interactions with the world, which you can then seize for faster training (includnig e.g. hindsight experience replay), and even model-based control

### [[Uncertainty]]

In particular for model-based RL: domain randomization for simulations. If you have a simulation (perhaps a learned model ("Model-based RL")), on which you train your agent, which isn't perfect, you should randomize it, so that your policy doesn't overfit to this model, which may differ from whatever the "reality" the model is trying to model. Instead, randomize the model (in a meaningful way), and have your policy learn to adapt to each of the models in the ensemble, and do as well as possible in average. You can give this a Bayesian interpreation, where your ensemble or models represents your uncertainty about the tru environment.
- You can apply this to learned models of human behavior, which are useful for in-simulation training of agents that will interact with humans. [Latent logic](https://www.latentlogic.com/) does this e.g.

### [[Exploration]]

Part of "learning to learn" is learning to explore the space of states and actions in a way that maximizes learning in a wide range of tasks. Curiosity / intrinsic motivation refers to methods of rewarding/encouraging behaviors that may lead to this.
- Rewarding novelty of **states**
- Rewarding diversity of **behaviours**
- Rewardgin **goals** that lead to learning progress.
  - See Oudeyer's work. [[Intrinsically Motivated Goal Exploration Processes]]
  - Schmidhuber's PowerPlay too.

### [[Imitation]]

Seize the knowlege in other agents. Can "learn to imitate" (see e.g. [this paper](https://arxiv.org/abs/1802.01557)), as per above examples. But are the best methods for this. Hecc, we need to learn to learn to imitate. Hmm, not sure where we are heding with this. 𝕣𝕖𝕔𝕦𝕣𝕤𝕚𝕧𝕖 𝕝𝕖𝕒𝕣𝕟𝕚𝕟𝕘
- Seizing natural language, in conjunction with demonstrations?


