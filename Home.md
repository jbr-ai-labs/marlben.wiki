# Marlben 

Marlben is a multi-agent reinforcement learning benchmark that satisifes the following desiderata:

**Variety**. First, the set of environments must contain both basic and specialized target environments. The former allow algorithms to be compared by standard metrics, such as learning speed and total reward, and the latter, by their ability to adapt to spefic complexities of multi-agent learning, such as coordination, long-term planning, cooperation, specialization, and information exchange. Due to this property, the proposed set of environments can be useful for a wide range of studies. It's worth noting that this property is an advantage over some of the existing framework sets, including [NeuralMMO](https://github.com/NeuralMMO/environment), on which we've built our environments.

**Unified structure**. Secondly, despite the diversity described above, the environments should have the same low-level structure, including information available to agents, actions, and their rewards. This property is important not only for ease of use and modification of environments to the needs of the researcher, but also for the applicability of the same algorithms to all environments. Compared to existing counterparts, one of the most popular sets of [Melting Pot](https://github.com/deepmind/meltingpot) environments is essentially a collection of many unrelated environments. As a consequence, often only a subset of the environments from this set are suitable for a single study.

**The variability of each environment**.

**Random generation**. Finally, environments contain an aspect of random (procedural) generation. Random generation makes environments more complex, as it requires agents to have more general and adaptive behavior in order to consistently maximize rewards. Specifically, we have implemented this aspect in all environments through the random generation of cell types on the maps inhabited by agents. It should be noted that in addition to randomly generated maps, we offer deterministic map options, as well as the ability to modify them by the user.

