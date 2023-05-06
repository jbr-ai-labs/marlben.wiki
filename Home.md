# Marlben 

Marlben is a multi-agent reinforcement learning benchmark that satisifes the following desiderata:

**Variety**. First, the set of environments must contain both basic and specialized target environments. The former allow algorithms to be compared by standard metrics, such as learning speed and total reward, and the latter, by their ability to adapt to spefic complexities of multi-agent learning, such as coordination, long-term planning, cooperation, specialization, and information exchange. Due to this property, the proposed set of environments can be useful for a wide range of studies. It's worth noting that this property is an advantage over some of the existing framework sets, including [NeuralMMO](https://github.com/NeuralMMO/environment), on which we've built our environments.

**Unified structure**. Secondly, despite the diversity described above, the environments should have the same low-level structure, including information available to agents, actions, and their rewards. This property is important not only for ease of use and modification of environments to the needs of the researcher, but also for the applicability of the same algorithms to all environments. Compared to existing counterparts, one of the most popular sets of [Melting Pot](https://github.com/deepmind/meltingpot) environments is essentially a collection of many unrelated environments. As a consequence, often only a subset of the environments from this set are suitable for a single study.

**The variability of each environment**.

**Random generation**. Finally, environments contain an aspect of random (procedural) generation. Random generation makes environments more complex, as it requires agents to have more general and adaptive behavior in order to consistently maximize rewards. Specifically, we have implemented this aspect in all environments through the random generation of cell types on the maps inhabited by agents. It should be noted that in addition to randomly generated maps, we offer deterministic map options, as well as the ability to modify them by the user.

## General information
In all environments, the map is a square or rectangular field, consisting of cells of different types. Each agent controls a character occupying one of the cells of the map. The character has numerical characteristics of health and two resources: water and food. Each turn, the agent loses one unit of both resources. If the level of one of the agent's resources is at zero, the agent loses health instead of that resource. The goal of each agent is to survive a fixed number of moves. If an agent's health drops to zero, their episode ends prematurely.

Cell types include:
- Grass - a base cell on which an agent can be placed.
- Forest - replenishes the food resource upon interaction. To interact, an agent must stand on a forest space. After the interaction, the forest is replaced by a bush (analogous to grass) for several turns, during which no agent can replenish the food resource on this cell.
- River - replenishes the resource of water when interacting with an agent. To interact, the agent must stand next to the river space.
- Rock - a base tile that cannot contain an agent.
- Lava - a cell that reduces the agent's health to zero.

Agents can move to neighboring cells in horizontal or vertical directions. Agents can only occupy grass, forest, or shrub spaces. When attempting to move onto a lava tile, the agent's health is reduced to zero. When trying to move towards river or stone tiles, the agent remains in place.

The information available to the agent in each state of the environment includes the type of each cell in a certain visibility radius around the agent, the characteristics of the agent itself (health and amount of resources), as well as the characteristics and location of other agents within its visibility radius.

An additional complication for reinforcement learning algorithms in our environments is the sparse reward. As a rule, the agent receives the only reward signal when the episode is terminated. This signal is positive (+1) if the agent successfully survives the fixed episode length and negative (-1) otherwise. It is worth noting that for algorithms from some other categories (for example, evolutionary), this feature does not play a role.

## List of environments
* [Arena](https://github.com/jbr-ai-labs/marlben/wiki/Arena)
* [Boss fight](https://github.com/jbr-ai-labs/marlben/wiki/Boss-fight)
* [Building](https://github.com/jbr-ai-labs/marlben/wiki/Building)
* [Colors](https://github.com/jbr-ai-labs/marlben/wiki/Colors)
* [Corridor](https://github.com/jbr-ai-labs/marlben/wiki/Corridor)
* [Deathmatch](https://github.com/jbr-ai-labs/marlben/wiki/Deathmatch)
* [Exploring](https://github.com/jbr-ai-labs/marlben/wiki/Exploring)
* [Gathering](https://github.com/jbr-ai-labs/marlben/wiki/Gathering)
* [Planting](https://github.com/jbr-ai-labs/marlben/wiki/Planting)
* [Predator-Prey](https://github.com/jbr-ai-labs/marlben/wiki/Predator-Prey)
* [PVE](https://github.com/jbr-ai-labs/marlben/wiki/PVE)
* [Raid](https://github.com/jbr-ai-labs/marlben/wiki/Raid)
* [Siege](https://github.com/jbr-ai-labs/marlben/wiki/Siege)
* [Spying](https://github.com/jbr-ai-labs/marlben/wiki/Spying)