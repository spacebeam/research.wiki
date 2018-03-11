# Reinforcement learning
One of the primary goals of the field of artificial intelligence (AI) is to produce fully autonomous agents that interact with their environment to learn optimal behaviors, improving over time through trial and error.

Crafting AI systems that are responsive and can effective learn has been a long-standing challenge, ranging from robots, which can sense and react to the world around them, to purely software-based agents, which can interact with natural language and multimedia.

A principled mathematical framework for experience-driven autonomous learning is reinforcement-learng (RL) combined with the property of deep learning to automatically compact low-dimensional representations (features) of high-dimensional representations data (e.g. images,text and audio).

Through crafting introduce biases into neural network architectures, particularly that of hierarchical representations, machine learning practicioners have made effective progress in adressing the curse of dimensionality.

The aim of this paper is join the StarCraft: Broodwar AI tournament conveying innovative ways in which neural networks can be used to bring us closer towards more general purpose systems.

Deep learning enables us to scale decision-making problems that were proviously intractable, i.e: settings with high-dimensional state and action spaces.

Unlike the handcrafted rules that have dominated chess-playing systems, AlphaGo was composed of neural networks that were trained using supervised and reinforcement learning, in combination with a traditional heuristic search algorithm.

RL is a general way of approaching optimisation problems by trial and error. A3C combines advantage updates with the actor-critic formulation, and relies on asynchronously updated policy and value function networks trained in parallel over several processing threads.

The use of multiple agents, situated in their own independent environments, not only stabilises improvements in the parameters, but conveys an additional benefit in allowing for more exploration to occur.

## Reward-driven behavior
The essence of RL is learning through interaction.

An RL agent interacts with its environment and, upon observing the consequences of its actions, can learn to alter its own behavior in response to rewards received.

This paradigm of trial-and-error learning has it roots in BEHAVIORAL PSYCHOLOGY, and is one of the main foundations of RL.

The other key influence on RL is optimal control, which has lent the mathematical formalism, most notable dynamic programming that underpin the field.

However, the challenge in that the agent needs to learn about the consequences of actions in the environment by trial and error, unlike in optimal control, a model of the state transition dynamics is not available to the agent.

Every interaction with the environment yields information, which the agent uses to update its knowledge, In a control and signal processing context, the observation would be described by a measurement / observation mapping in a state-space-model that depends on the current state mapping the previously applied action.

## Model-based RL
The key idea behind model-based RL is to learn a transition model that allows for simulation of the environment without interacting with the environment directly.

Model-based RL does not assume specific prior knowledge. However, in practice, we can incorporate prior knowledge (e.g., physics based models to speed up learning.) Model learning plays an important role in reducing the amount of required interactions with the (real) environment, which may be limited in practice.

An orthogonal approach to speeding up learning is to exploit parallel computation, in particular, methods for training networks through asynchronous gradient updates have been developed for use on both single machines and distributed systems.

By keeping a canonical set of parameters that are read by and updated in an asynchronous fashion by multiple copies of a single network, computation can be efficiently distributed over both processing cores in a CPU, and across CPUs in a cluster of machines.