## Introduction

Reinforcement learning (RL) is a class of deep learning where an agent (the machine) is introduced to an environment and is given the ability to perform actions. The agent is not explicitly told what to do. Rather, rewards (both positive and negative) are given upon completion for certain actions.

An example of this is a robotic vacuum. The vacuum is the agent in this scenario, and suppose it is allowed four different actions at any one time: move forward, turn right, turn left, or return to the dock to recharge the battery. Performing any one of these actions will not induce a reward each time. However, if the agent happens to move over a piece of dirt, it receives a positive reward. Running out of battery provides a massive negative reward.

When the vacuum is introduced to an environment, on the offset it will have almost no idea how to keep a floor clean. It needs time to learn the right sequence of motions in order to maximize the reward (and hopefully this maximization results in a clean floor). This will only be done if the RL model is set up appropriately. That is, the rewards receive after performing actions will propagate throughout the agent's network and modify its future behavior.

Sources:
* [1](https://twimlai.com/twiml-talk-193-advanced-reinforcement-learning-data-science-for-social-impact-with-vukosi-marivate/)

## Inverse RL

In contrast to regular RL, where behaviors are learned using rewards and punishments to reinforce decision-making, inverse RL is the process of figuring out a reward function by observing the behavior of expert agents. Back to the robotic vacuum example, suppose we provide a reward function to several of these vacuums and then, through many months of work, they become really good cleaners. We then introduce a novice vacuum to the space and _we don't provide it the reward function_. With inverse RL, this novice vacuum would need to observe the behavior of the expert vacuums to try and figure out the reward function that drives them, after which it would use this function to become a pro vacuum itself.

Sources:
* [1](https://twimlai.com/twiml-talk-193-advanced-reinforcement-learning-data-science-for-social-impact-with-vukosi-marivate/)

## Multiple agent RL

Instead of one agent, multiple agents will be introduced to an environment and must learn to work together to achieve the desired reward.

Sources:
* [1](https://twimlai.com/twiml-talk-193-advanced-reinforcement-learning-data-science-for-social-impact-with-vukosi-marivate/)