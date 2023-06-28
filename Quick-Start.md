# Getting Started

## Installation
This section contains installation methods

### Requirements

#### OS requirements
Library was tested on the following OS versions:
- Windows 11 
- Ubuntu 22.04
- macOS 12 Monterey

Minimal working hardware parameters:
- CPU: Intel(R) Core(TM) i7-9750H CPU @ 2.60GHz
- 16GB RAM
- NVidia RTX 2060


`Python3.9` or higher is required

List of dependency versions can be found here: https://github.com/jbr-ai-labs/marlben/blob/main/requirements.txt

### Automatic installation from GitHub via Pip
1. [Optional] If you using conda or another python environment manager, you may create a separate environment first.
2. Run `pip install marlben==1.0.1` in your Terminal. Wait for installation to complete.
3. [Optional] Install [RLLib](https://docs.ray.io/en/latest/rllib/index.html) integration: `pip install marlben[rllib]==1.0.1`

### Automatic installation via setup script
1. [Optional] If you using conda or another python environment manager, you may create a separate environment first.
1. Clone the repository: `git clone https://github.com/jbr-ai-labs/marlben`
1. Move to the root folder of the package: `cd marlben`
2. Run `pip install setup.py` in your Terminal from the root folder of the package. Wait for installation to complete.

### Manual installation via Pip
1. [Optional] If you using conda or another python environment manager, you may create a separate environment first.
1. Clone the repository: `git clone https://github.com/jbr-ai-labs/marlben`
1. Move to the root folder of the package: `cd marlben`
2. Run `pip install -r requirements.txt` in your Terminal. Wait for installation to complete.
3. Run `pip install --no-index --find-links=./` in your Terminal. Wait for installation to complete.

### Manual installation via Conda
1. [Optional] If you using conda or another python environment manager, you may create a separate environment first.
1. Clone the repository: `git clone https://github.com/jbr-ai-labs/marlben`
1. Move to the root folder of the package: `cd marlben`
2. Run `conda env update --file environment.yml --name base` in your Terminal. Wait for installation to complete.

## Available Integrations
### RLLib
`RLLib` integration example can be seen in `train.py`

To run `train.py`, full installation is required:
```
pip install marlben[rllib]==1.0.1
```

#### Troubleshooting
In case of the following error:
```
undefined symbol: cublasLtHSHMatmulAlgoInit, version libcublasLt.so.11
```

Run `pip3 uninstall nvidia_cublas_cu11`

### PettingZoo
All environment classes inherit from the base [Env](https://github.com/jbr-ai-labs/marlben/blob/main/marlben/core/env.py) class, which implements `ParallelEnv` API from `PettingZoo`:
- [observation_space](https://github.com/jbr-ai-labs/marlben/blob/main/marlben/core/env.py#L59)
- [action_space](https://github.com/jbr-ai-labs/marlben/blob/main/marlben/core/env.py#L99)
- [reset](https://github.com/jbr-ai-labs/marlben/blob/main/marlben/core/env.py#L125)
- [step](https://github.com/jbr-ai-labs/marlben/blob/main/marlben/core/env.py#L172)

## Launching an environment
### Common information
All environments are compatible with OpenAI Gym interface. Hence, you may create an environment instance using `gym.make()` method. This is a simple method to get started with MARLBEN, as it is not require you to specify any additional parameters for the environment.


A simple example:
```
import gymnasium as gym
import marlben

env = gym.make("MARLBEN-BossFight-v1")
```

Alternatively, you may create an environment instance by directly calling a constructor method of corresponding class. This way, you will be able to create an environment with a customized configuration. Use this method if you want to simplify a task or make it harder to solve.

A simple example:
```
from marlben.envs import BossFight, BossFightConfig

env = BossFight(BossFightConfig())
```

For the full list of available environments, their descriptions and additional configuration suggestions please, reffer to the [list of environments](https://github.com/jbr-ai-labs/marlben/wiki/MARLBEN-Environments#list-of-environments) page.

## Environment API
A basic API of all environments implements an OpenAI Gym environment API:

* `env.reset()` - resets an environment to the initial state. Returns a dictionary, which maps an agent ID to it's observation, а reward and a done flag for each agent.
* `env.step(action)` - as an argument, takes a dictionary, which maps an agent ID to it's action.

Note, that MARLBEN environments do not support default `env.render()` method. If you want to visualize an environment, see the section "Rendering" below.

### Observation description

An observation for a single agent is a dictionary, that contains information about entities (`"Entity"` key) and about visible part of the map (`"Tile"` key). 

For entities, there are a number of available continuous (`"Continuous"` key) and discrete (`"Discrete"` key) features. By default, there may be represented up to 100 agents with the current agent always going first.

For tiles, there are also a number of available continuous (`"Continuous"` key) and discrete (`"Discrete"` key) features. For simplicity, a visible part of the map is flattened to a vector and have a dimensionality of `n_tiles X n_features`. Feel free to reshape it back if you need to.

The most simple method to get specific information from an observation is to use `marlben.scripting.Observation` class, which allows you to get a required information from observation dictionary using `Observation.attribute` method and fields of `marlben.io.stimulus.Serialized.Entity` and `marlben.io.stimulus.Serialized.Tile` classes.

## Action description
Depending on the environment type, there may be a different actions subsets available. Please, refer to the list of environments for more information.

In MARLBEN, each agent's action is represented as a dictionary. In this dictionary, agent may declare multiple types of actions:

* `marlben.io.action.Move` - action that allows an agent to move within the map. Enabled for all environments by default.
* `marlben.io.action.Attack` - allows to attack another entity with specified attack type. Requires `Combat` system to be enabled. 
* `marlben.io.action.Build` - allows to build an unpassable rock at the previous position. Requires `Building` system to be enabled.
* `marlben.io.action.Plant` - allows to plant a Food resource by spending Water resource. Requires `Planting` system to be enabled.
* `marlben.io.action.Share` - allows to share a given amount of specified resource with another entity. Requires `Sharing` system to be enabled.

Note, that agent not necessary need to perform all types of available actions at each turn, so some of this action may epsent in the action dictionary. For each of desired action types, agent must specify a dictionary of this action type parameters. For example, `Move` action requires a `Direction` to be specified.

An example action dictionary for a single agent:
```
from marlben.io import action

env.step(
    {
        <agent_id>:
            {
                action.Move: {action.Direction: action.North.index},
                action.Attack: {action.Style: action.Range.index, action.Target: 1}
            }
    }
)
```
<a name="baselines"></a>
## Comparing to heuristic baselines
For most of the provided environment we implemented heuristic baselines. Such heuristics baselines may be used to measure an efficiency of your own agents.

### Scrtipted agents

For the `Boss Fight` and `Raid` environments it's highly recommended to use `BossFightTankAgent`, `BossRaidFighterAgent` and `BossRaidHealerAgent` as a scripted baselines. Definition of this scripted agents can be found [here](https://github.com/jbr-ai-labs/marlben/blob/main/scripted/environments/bossfight.py), the example of usage can be found [here](https://github.com/jbr-ai-labs/marlben/blob/main/tests/behavior/test_bossraid.py).

For the `Gathering`, `Exploring`, `Spying` and `Colors` environments it's highly recommended to use `ObscuredAndExclusiveGatheringAgent`, which is defined [here](https://github.com/jbr-ai-labs/marlben/blob/main/scripted/environments/gathering.py). Example of it's usage can be found [here](https://github.com/jbr-ai-labs/marlben/blob/main/tests/behavior/test_exploring.py).

You also can use basic NMMO scripted [agents](https://github.com/jbr-ai-labs/marlben/blob/main/scripted/baselines.py). However, this agents may provide you with less solid baseline solutions for the environments listed above because of theirs general purpose policies. 