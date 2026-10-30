# HIVEX: Environments

_Multi-Agent Reinforcement Learning environment suite with a focus on critical ecological challenges. The environments in this repository are made with [Unity](https://unity.com/) game engine and build for windows and linux systems._

## About

The motivation of the hivex suite is to provide advanced reinforcement learning benchmarking environments with an emphasis on: (1) **_real-world_** scenarios, (2) **_multi-agent_** systems, (3) investigating problems and solutions with **_high impact on society_**.

## ⚡ Quick Overview (TL;DR)

- Download available [HIVEX Environments](https://github.com/hivex-research/hivex-environments)
- Reproducing HIVEX baselines results: [Train-Test-Pipeline Script](https://github.com/hivex-research/hivex/blob/main/src/hivex/training/baseline/ml_agents/train_test_pipeline.py)
- Additional frameworks: [Training Examples](https://github.com/hivex-research/hivex/tree/main/src/hivex/training/examples)
- [HIVEX Leaderboard](https://huggingface.co/spaces/hivex-research/hivex-leaderboard) on Huggingface 🤗
- [HIVEX result plots](https://github.com/hivex-research/hivex-results) on GitHub :octocat:
- Paper: [ICLR](https://openreview.net/pdf?id=ySmovxuDMi), [Extended Version](https://arxiv.org/abs/2501.04180)
- Spotlight [oral](https://iclr.cc/virtual/2025/36914) at ICLR 2025 Workshop on Tackling Climate Change with Machine Learning: Data-Centric Approaches in ML for Climate Action.

## Available Environments

| Thumbnail | Title | Tag | Tasks | Difficulty Levels |
| --- | --- | --- | --- | --- |
| <a href="https://github.com/hivex-research/hivex-environments/blob/main/environments/Hivex_WindFarmControl/"><img src="https://github.com/hivex-research/hivex/blob/main/docs/images/WFC_thumb.jpg" height="auto" width="300" style="border-radius:10px" alt="Wind Farm Control"></a> | Wind Farm Control | <code>WindFarmControl</code> | <code>2</code> | <code>9</code> |
| <a href="https://github.com/hivex-research/hivex-environments/blob/main/environments/Hivex_WilfireResourceManagement/"><img src="https://github.com/hivex-research/hivex/blob/main/docs/images/WRM_thumb.jpg" height="auto" width="300" style="border-radius:10px" alt="Wildfire Resource Management"></a> | Wildfire Resource Management | <code>WildfireResourceManagement</code> | <code>3</code> | <code>10</code> |
| <a href="https://github.com/hivex-research/hivex-environments/blob/main/environments/Hivex_DroneBasedReforestation/"><img src="https://github.com/hivex-research/hivex/blob/main/docs/images/DBR_thumb.jpg" height="auto" width="300" style="border-radius:10px" alt="Drone-Based Reforestation"></a> | Drone-Based Reforestation |<code>DroneBasedReforestation</code> | <code>7</code> | <code>10</code> |
| <a href="https://github.com/hivex-research/hivex-environments/blob/main/environments/Hivex_OceanPlasticCollection/"><img src="https://github.com/hivex-research/hivex/blob/main/docs/images/OPC_thumb.jpg" height="auto" width="300" style="border-radius:10px" alt="Ocean Plastic Collection"></a> | Ocean Plastic Collection | <code>OceanPlasticCollection</code> | <code>4</code> | <code>-</code> |
| <a href="https://github.com/hivex-research/hivex-environments/blob/main/environments/Hivex_AerialWildfireSuppression/"><img src="https://github.com/hivex-research/hivex/blob/main/docs/images/AWS_thumb.jpg" height="auto" width="300" style="border-radius:10px" alt="Aerial Wildfire Suppression"></a> | Aerial Wildfire Suppression | <code>AerialWildFireSuppression</code> | <code>9</code> | <code>10</code> |

## Versions

The players are published as [releases](https://github.com/hivex-research/hivex-environments/releases) of this repository, one per environment and version: release `<Name>-v<version>` holds `Hivex_<Name>_win.zip` and `Hivex_<Name>_linux.zip`, each a folder `Hivex_<Name>_<os>/` with the player inside. Version `0.0.0` is the players published in November 2024 (Unity 2021.3, ML-Agents release 19); from `1.0.0` on they are built by the Unity projects' GitHub workflows (Unity 6, ML-Agents 4.1) when a version tag is pushed.

The [hivex](https://github.com/hivex-research/hivex) package downloads the version a training config names:

```python
from hivex.environments import environment_path

folder = environment_path("DroneBasedReforestation", "1.0.0")  # fetched into ~/.hivex/environments on first use
```

## How to use the registry (optional):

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

## 🎤 Talks and Presentations

- Spotlight and oral [presentation](https://iclr.cc/virtual/2025/36914) at the International Conference on Learning Representations (ICLR) 2025 as part of the [Workshop](https://iclr.cc/virtual/2025/workshop/23966) on Tackling Climate Change with Machine Learning: Data-Centric Approaches in ML for Climate Action.
- YouTube video of the [virtual presentation](https://www.youtube.com/watch?v=ErxysjNYnx0) at ICLR 2025.

## 📝 Citing HIVEX

If you are using hivex in your work, please cite our paper [HIVEX: A High-Impact Environment Suite for Multi-Agent Research (extended version)](https://arxiv.org/pdf/2501.04180):

```bibtex
@article{siedler_hivex_2025,
	title = {{HIVEX}: A High-Impact Environment Suite for Multi-Agent Research (extended version)},
	url = {http://arxiv.org/abs/2501.04180},
	doi = {10.48550/arXiv.2501.04180},
	shorttitle = {{HIVEX}},
	abstract = {Games have been vital test beds for the rapid development of Agent-based research. Remarkable progress has been achieved in the past, but it is unclear if the findings equip for real-world problems. While pressure grows, some of the most critical ecological challenges can find mitigation and prevention solutions through technology and its applications. Most real-world domains include multi-agent scenarios and require machine-machine and human-machine collaboration. Open-source environments have not advanced and are often toy scenarios, too abstract or not suitable for multi-agent research. By mimicking real-world problems and increasing the complexity of environments, we hope to advance state-of-the-art multi-agent research and inspire researchers to work on immediate real-world problems. Here, we present {HIVEX}, an environment suite to benchmark multi-agent research focusing on ecological challenges. {HIVEX} includes the following environments: Wind Farm Control, Wildfire Resource Management, Drone-Based Reforestation, Ocean Plastic Collection, and Aerial Wildfire Suppression. We provide environments, training examples, and baselines for the main and sub-tasks. All trained models resulting from the experiments of this work are hosted on Hugging Face. We also provide a leaderboard on Hugging Face and encourage the community to submit models trained on our environment suite.},
	number = {{arXiv}:2501.04180},
	publisher = {{arXiv}},
	author = {Siedler, Philipp Dominic},
	urldate = {2025-01-22},
	date = {2025-01-21},
	eprinttype = {arxiv},
	eprint = {2501.04180 [cs]},
	keywords = {Computer Science - Artificial Intelligence, Computer Science - Computer Science and Game Theory, Computer Science - Multiagent Systems},
}
```
