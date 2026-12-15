# HIVEX: Environments

_A Multi-Agent Environment Suite for Simulated Ecological Challenges_

## About

HIVEX is an environment suite to benchmark multi-agent research on ecological challenges: five simulated scenarios in which the agents' returns are coupled through shared resources, shared observations and team rewards, each with a main task, sub-tasks and terrain levels or layout patterns. The environments are built with the [Unity](https://unity.com/) game engine and the [ML-Agents Toolkit](https://github.com/Unity-Technologies/ml-agents), and are published here as compiled players for Windows and Linux. Training code, configurations and baselines (parameter-sharing PPO against random, no-op and rule-based reference policies on every task and level, and a comparison of IPPO, MAPPO, HAPPO and QMIX under one training and evaluation protocol) live in the [hivex](https://github.com/hivex-research/hivex) repository.

## ⚡ Quick Overview (TL;DR)

- Players: the [releases](https://github.com/hivex-research/hivex-environments/releases) of this repository, one per environment and version
- Training and test code: [hivex](https://github.com/hivex-research/hivex), with the [ML-Agents](https://github.com/hivex-research/hivex/blob/main/src/hivex/training/baseline/ml_agents/train_test_pipeline.py) and [TorchRL](https://github.com/hivex-research/hivex/blob/main/src/hivex/training/baseline/torchrl/train_test_pipeline.py) baseline pipelines
- Baseline results: [hivex-results](https://github.com/hivex-research/hivex-results) (logs, test returns, learning curves)
- Trained policies: [hivex-checkpoints](https://huggingface.co/hivex-research/hivex-checkpoints) on Hugging Face
- Paper: _HIVEX: A Multi-Agent Environment Suite for Simulated Ecological Challenges_, NeurIPS 2026 Workshop on Trustworthy AI for Good. An earlier version is on [arXiv](https://arxiv.org/abs/2501.04180).
- HIVEX Leaderboard: offline while the environments are reworked; it returns with the next release

## Available Environments

Agents: the default count, in brackets the range of the agent-count study. Levels: terrain elevation levels; patterns: turbine layouts. Observations and actions are per agent. The task, reward and parameter details of each environment are in its folder.

| Thumbnail | Environment | Tag | Agents | Tasks | Levels / patterns | Observations | Actions | Episode (decisions) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| <a href="environments/Hivex_WindFarmControl/"><img src="https://raw.githubusercontent.com/hivex-research/hivex/main/docs/images/WFC_thumb.jpg" height="auto" width="300" style="border-radius:10px" alt="Wind Farm Control"></a> | [Wind Farm Control](environments/Hivex_WindFarmControl/) | `WindFarmControl` | 8 turbines (1–16) | 3 | 9 patterns | vector 31 | 3 discrete (yaw) | 2000 steps (400) |
| <a href="environments/Hivex_WildfireResourceManagement/"><img src="https://raw.githubusercontent.com/hivex-research/hivex/main/docs/images/WRM_thumb.jpg" height="auto" width="300" style="border-radius:10px" alt="Wildfire Resource Management"></a> | [Wildfire Resource Management](environments/Hivex_WildfireResourceManagement/) | `WildfireResourceManagement` | 9 towers | 3 | 5 levels | vector 35 | 4 × 3 discrete, masked | 300 (300) |
| <a href="environments/Hivex_DroneBasedReforestation/"><img src="https://raw.githubusercontent.com/hivex-research/hivex/main/docs/images/DBR_thumb.jpg" height="auto" width="300" style="border-radius:10px" alt="Drone-Based Reforestation"></a> | [Drone-Based Reforestation](environments/Hivex_DroneBasedReforestation/) | `DroneBasedReforestation` | 3 drones (1–9) | 5 | 5 levels | vector 207, two 32 × 32 cameras | 2 continuous, drop | 2000 steps (400) |
| <a href="environments/Hivex_OceanPlasticCollection/"><img src="https://raw.githubusercontent.com/hivex-research/hivex/main/docs/images/OPC_thumb.jpg" height="auto" width="300" style="border-radius:10px" alt="Ocean Plastic Collection"></a> | [Ocean Plastic Collection](environments/Hivex_OceanPlasticCollection/) | `OceanPlasticCollection` | 3 vessels (1–6) | 4 | – | vector 20, 25 × 25 × 2 grid | 2 discrete | 2000 steps (400) |
| <a href="environments/Hivex_AerialWildfireSuppression/"><img src="https://raw.githubusercontent.com/hivex-research/hivex/main/docs/images/AWS_thumb.jpg" height="auto" width="300" style="border-radius:10px" alt="Aerial Wildfire Suppression"></a> | [Aerial Wildfire Suppression](environments/Hivex_AerialWildfireSuppression/) | `AerialWildfireSuppression` | 3 planes (1–12) | 9 | 5 levels | vector 90, 42 × 42 camera | 1 continuous, drop | 3000 steps (600) |

Terrain, weather, layouts and pollution fields are procedurally generated from a seed, so train and test scenarios differ by seed and evaluation is zero-shot. Every environment exposes its task, its level or pattern and its couplings (team-reward weight, neighbour observations, shared resources) as environment parameters, so a coupling can be switched off to isolate a skill or introduced step by step for curriculum training. Built-in reference policies (random, no-op, rule-based) put the baseline numbers in context.

## Versions

The players are published as [releases](https://github.com/hivex-research/hivex-environments/releases) of this repository, one per environment and version: release `<Name>-v<version>` holds `Hivex_<Name>_win.zip` and `Hivex_<Name>_linux.zip`, each a folder `Hivex_<Name>_<os>/` with the player inside. They are built by the Unity projects' GitHub workflows (Unity 6, ML-Agents 4.1) when a version tag is pushed. Version `0.0.0` is the reworked suite the paper reports on.

The [hivex](https://github.com/hivex-research/hivex) package downloads the version a training config names:

```python
from hivex.environments import environment_path

folder = environment_path("DroneBasedReforestation", "0.0.0")  # fetched into ~/.hivex/environments on first use
```

The zips under `environments/<Name>/` in this repository are the November 2024 players (Unity 2021.3, ML-Agents release 19) of the ICLR 2025 workshop version of the paper. They are kept for reference; the current paper, configs and baselines use the released players above.

## How to use the registry (optional)

https://unity-technologies.github.io/ml-agents/Unity-Environment-Registry/

The registry file always points at the latest release of each environment.

```python
from mlagents_envs.registry import UnityEnvRegistry

registry = UnityEnvRegistry()
registry.register_from_yaml("https://raw.githubusercontent.com/hivex-research/hivex-environments/main/hivex_environment_registry.yaml")
# Available tags are:
# WindFarmControl, WildfireResourceManagement, DroneBasedReforestation, OceanPlasticCollection, AerialWildfireSuppression
env = registry["environment_tag"].make()
```

## 📝 Citing HIVEX

If you use HIVEX in your work, please cite the paper:

```bibtex
@inproceedings{siedler_hivex_2026,
	title = {{HIVEX}: A Multi-Agent Environment Suite for Simulated Ecological Challenges},
	author = {Siedler, Philipp Dominic},
	booktitle = {NeurIPS 2026 Workshop on Trustworthy AI for Good},
	year = {2026},
}
```

An earlier version, _HIVEX: A High-Impact Environment Suite for Multi-Agent Research (extended version)_, is on [arXiv](https://arxiv.org/abs/2501.04180) and was a spotlight and [oral](https://iclr.cc/virtual/2025/36914) at the ICLR 2025 Workshop on Tackling Climate Change with Machine Learning ([video](https://www.youtube.com/watch?v=ErxysjNYnx0)).
