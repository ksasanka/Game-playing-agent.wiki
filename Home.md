Welcome to the Game-playing-agent wiki!

Good part of the notes here is based on Aritificial Intelligence: A modern approach

Any intelligent agent percepts environment through sensors and acts through actuators. Below are the some common environment classifications:

1. Fully vs. partially observable: Depending on whether agents sensors give access to the complete or partial state of environments 
2. Single vs. multi-agent: Based on whether an agent is in an isolated environment (sudoku) or in a environment surrounded by other agents (chess, autonomous driving agent etc.) With in multi-agent environment, there could be competetive or cooperative environments
3. Deterministic vs. stochastic: Whether the next state of environment is completely determined by the current state
4. Sequential or episodic: Whether an action by the agent has impact on future state. For example and ageent detecting faulty items on manufacturing line is episodic, while an agent playing chess is sequential. 
5. Discrete or continuous: Depending on how time is handled in percieving and acting. For example, autonmous driving agent is continuous. 


Agent programs can be broadly divided into 
* Simple reflex agents: Agent selects action based on current percept - a simple condition-action rule based program
* Model based reflex agents:To handle partial observability the agent needs to keep track of the part of world which is invisible now. For example when changing lanes, the autonomous driving agent need to predict the current state of surrounding based on its past percepts. Essentially the agent applies model to keep track of its invisible surroundings. 
* Goal based agent: Agent takes decision based on the goal. This involves a consideration of future - "What will happen if I do this action?
* Utility-based agent: Agent takes action based on utility function. Utility function (or expected utility function) is internalization of performance of the agent. 


