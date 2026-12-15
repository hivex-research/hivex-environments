# HIVEX: Wind Farm Control Environment

Each agent yaws one turbine of a wind farm. A turbine's power is $P_i = \min(1, U_i^3 \cos^{1.88}\gamma_i)$ at the wind speed $U_i$ its rotor receives and its yaw misalignment $\gamma_i$. Turbines are coupled through wakes: every turbine slows the wind downstream of it, and a yawed turbine deflects its wake sideways, giving up own power for its neighbours'. The reward mixes own and farm-average power, so the return is the percentage of rated energy captured and wake steering is a credit-assignment problem: the steering turbine pays the full cost and receives a share of the gain. Each turbine observes its three nearest neighbours, whose wind speed is also the only early warning of a gust front in the Avoid Damage task.

A rule-based controller that turns every turbine straight into its local wind leaves the wake losses untouched: 5–9% of the farm's power on most layouts, 12% on the grid and 34% on the single-row chain layout.

## Environment Features and Process

<img src="../../docs/images/WFC_desc.jpg" width="auto" style="border-radius:10px" alt="Wind Farm Control Environment Features">

<img src="../../docs/images/WFC_process.jpg" width="auto" style="border-radius:10px" alt="Wind Farm Control Environment Process">

## Environment Specifications

- Episode Length: 2000 steps, a decision every 5 steps (400 decisions)
- Agent Count: 8 (1–16 on the Random layout)
- Neighbour Count: 3 (nearest)
- Layout Patterns: 0 Default, 1 Grid, 2 Chain, 3 Circle, 4 Square, 5 Cross, 6 Two Rows, 7 Field, 8 Random

**Vector Observations (31)** - Stacks: 1 - Normalized: True
- Turbine Location (2)
- Turbine Direction (2)
- Wind Direction (2)
- Yaw Error (2): $(\sin\gamma, \cos\gamma)$
- Wind Speed (1): $U/2$ at the rotor
- Power (1): $P \in [0, 1]$
- Neighbours (3 × 7): present flag, relative location (2), direction (2), wind speed, power

**Discrete Actions (1)**
- Branch 0 - Rotate Turbine (3), 0.5 degrees per step:
    - 0: Do Nothing
    - 1: Rotate Left
    - 2: Rotate Right

## Tasks

- **0 - Main Task: Farm Energy** - Turbines yaw to capture wind energy; because each turbine slows the wind for its downstream neighbours, upstream turbines can raise farm output by yawing slightly out of the wind to steer their wakes away. The reward weights farm-average power higher than the turbine's own power, which makes this a credit-assignment problem.
- **1 - Subtask: Avoid Damage** - Gust fronts sweep across the farm. A turbine facing into a gust trips and is damaged; it must yaw out of the gust in time and back into the wind afterwards. Upstream turbines meet each gust first.
- **2 - Subtask: Individual Energy** - The same physics as the main task, but each turbine is rewarded for its own power only. Wake steering never pays off for the steering turbine, so this task isolates the effect of the shared reward term.

## Rewards

All rewards are paid at every time step, divided by the horizon $T = 2000$ and multiplied by 100, so the episode return is 100 times the episode mean of the per-step term. Wind speeds are normalised so that the mean free-stream speed and the rated power are both 1.

- **Farm Energy** - $r_i = (0.25\, P_i + 0.75\, \bar{P}) \cdot 100/T$, the turbine's own power mixed with the farm-average power $\bar{P}$. Return range $[0, 100]$.
- **Avoid Damage** - $r_i = (P_i - D_i) \cdot 100/T$: own power minus the damage rate $D_i$ caused by gusts. Return range $[-100, 100]$.
- **Individual Energy** - $r_i = P_i \cdot 100/T$: own power only, with the same wake physics as Farm Energy. Return range $[0, 100]$.

| Reward term | Farm Energy | Avoid Damage | Individual Energy |
| --- | --- | --- | --- |
| Own power $P_i$ | 0.25 | 1 | 1 |
| Farm power $\bar{P}$ | 0.75 | 0 | 0 |
| Damage $D_i$ | 0 | -1 | 0 |

Wakes follow the Jensen model with a cosine lateral profile, combined over upstream turbines as a root sum of squares; the wake centre is deflected by yaw (Jiménez model, amplified threefold so that steering pays off at the arena's turbine spacing). A turbine whose rotor-normal wind speed exceeds the cut-out speed 1.5 trips and produces nothing while damaged; delivered power follows available power with rotor inertia. In Avoid Damage three gust fronts cross the farm per episode along the main wind direction, raising the free-stream speed to twice the mean; a turbine avoids damage by yawing more than about 41° out of the wind.

## Environment Parameters

- `pattern`: layout, 0–8 (see above)
- `task`: 0 Farm Energy, 1 Avoid Damage, 2 Individual Energy
- Optional: `agent_count` (Random layout only, 1–8, default 8), `decision_period` (5), `episode_length` (2000), `wake` (0/1), `own_power_weight` (0.25), `wind_speed` (1.0), `wind_direction` (prevailing direction in degrees counter-clockwise from +x, 0 = along the rows), `wind_direction_spread` (standard deviation of the episode's base direction, 10; 180 or more means uniform), `reward_scale` (100), `reference_policy` (0 agent, 1 random, 2 greedy)
