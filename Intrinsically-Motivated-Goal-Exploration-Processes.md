
[Intrinsically Motivated Goal Exploration Processes with Automatic Curriculum Learning](https://arxiv.org/abs/1708.02190)

A couple of definitions.
* An **Agent** is a function that maps observations to actions (aka. decisions). It may also have internal states (memory). E.g. you see a tree while driving, and you remember your knowledge of physics, and perform the action “turn right”.
* An **Environment** is a function that maps actions to observations. It may also have internal states (non-observable degrees of freedom). E.g. You turn right, and your particular environment is such that your new observation is a clear road. You are safe, phew.

We have an agent that we want be able to achieve a diversity of goals in an environment. Here is how we have the agent learn:

Every n time steps, the agent chooses a goal (which may be a particular observation, or a series of observations). It may decide on a goal according to its current observations, and memory (which together we may call context). The function that decides on a goal is called GoalPolicy. 

For the next n time steps, it performs a series of actions that it thinks will get it to that goal. The function deciding which series of actions to perform for any given goal, is called MetaPolicy, to distinguish it from whatever process is performing the individual actions themselves (which is usually reserved the name policy).

After performing the actions, we see the outcome of our run, and use it to improve our MetaPolicy. We won’t get into details of how. The simplest way is to have a MetaPolicy which just looks into a memory-database of all previous (context, series of actions, outcome) tuples, and finds the one with most similar context to the current context, and most similar outcome to the desired goal. Then the process of “updating” the MetaPolicy is simply to store the new “memory” (context, series of actions, outcome), after performing the series of actions.

We also use the outcome to update the GoalPolicy. Oudeyer proposes a way to do this, called the Learning Progress (LP) hypothesis. After performing the actions, we see how close the outcome is to the reward, and see in our memory, how close we were the last time we attempted this goal. If we are getting closer, then we increase the probability of choosing that reward in the next time step.

Exploring goals by tracking their learning progress is supposed to automatically create a curriculum for the agent, whereby it first learns to achieve “easy” goals, before learning more “difficult” goals. We may also track the learning progress of several goals togethers (goal spaces), rather than individual goals, if there are too many, maybe a whole continuum of them. This is the case of the robot experiment below, where we track learning progress in controlling the hand, the joystick, etc. But each of those is actually a space of goals (for hand, the space of all hand positions). What we may do is then choose a goal space with probability according to its learning progress, and then within that space we choose a goal. We then call the GoalSpacePolicy to the function choosing goal spaces, and GoalPolicy to the function choosing goals within each particular goal space.

### But, fundamentally, why would some goals be harder to achieve than others?

The typical agent in Oudeyer’s experiments is a robot that begins by performing random motor commands. Sending random commands to the joints of a robot doesn’t typically perform much interesting. It certainly doesn’t uniformly explore the space of all poses and gestures of the robot. Think of how a person having a strong seizure doesn’t explore a big part of body-pose space.

Think of the left blob here as the space of motor commands, and the right plane as the space of body gestures. The mapping is very non-uniform. It’s only very particular motor commands that map to most of the non-trivial gestures.

![](https://i.ibb.co/nbQPf4F/Screenshot-from-2019-11-11-23-56-21.png)

But now, imagine that the robot is in front of a joystick, which controls another robot arm, which if pushed the right way, will move a tennis ball

![](https://i.ibb.co/r5vnmxz/Screenshot-from-2019-11-11-23-58-14.png)

Now, the space of motor commands that produce arm movements near the joystick, is small. But the space of movements that move the joystick is even smaller. And the space of movements that move the joystick in ways that move robotic arm in interesting ways is even smaller, and the space of movements that move the joystick kin ways that move arm in ways the move the ball, is ridiculously small. Think of a series of mappings like the one above, composed one after another. The mapping becomes more and more non-uniform. The space of motor commands mapping to movements of the ball is a super small fraction of all motor commands.

This is the sense in which in Oudeyer’s experiments some tasks are easier than others. Starting with random motor commands, you won’t learn to move the ball, but you may learn to move your arm. So you start with that. At the beginning you produce goals mainly for the position of the robot’s hand, because those are the ones that produce some learning progress. Once you start to achieve the goals succesfully, you are no longer exploring uniformly in motor-command space, but you are exploring uniformly in robot-hand space (assuming you produce goals for the hand uniformly), which makes it much more likely to touch the joystick. The learning progress in controlling the joystick is much higher when uniformly exploring robot-hand space. This process of nested tool use continues, until we begin learning to control the ball by uniformly exploring the space of the white robotic arm’s degrees of freedom.

See more thoughts [here](https://docs.google.com/document/d/1YaIiGhuAE8JLTpB3s45OrfNRJm36eo_isiy-qu4F_co/edit?usp=sharing)