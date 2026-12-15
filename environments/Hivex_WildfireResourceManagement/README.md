# HIVEX: Wildfire Resource Management Environment

Nine agents, one per watch tower on a 3 × 3 grid, each own 1.0 units of firefighting resources that they station in steps of 0.1 at their own or their three nearest towers while a wildfire moves across the terrain. A tower's threat $\theta_k$ rises as a fire approaches; its performance is $\theta_k s_k$, the threat times the resources stationed there by all agents. Agent $i$ is paid for the performance its own resources meet and for the team's, scaled so that returns lie in $[0, 100]$. The resources do not act on the fire: the task is to keep them where the threat is. Own allocations are complements, so the agents must agree on which threatened tower to back (a coordination game) and share the collective term (credit assignment); each observes its three neighbouring towers.

The fire is the cellular automaton of the Aerial Wildfire Suppression environment, stepped once per decision; when it has burnt out, a new one starts at a site drawn in proportion to the fire danger (warm, dry, clear). A rule-based controller that moves one unit per step to the reachable tower with the highest marginal value scores 26–34 on the main task; a random policy scores about 4.

## Environment Features and Process

<img src="../../docs/images/WRM_desc.jpg" width="auto" style="border-radius:10px" alt="Wildfire Resource Management Environment Features">

<img src="../../docs/images/WRM_process.jpg" width="auto" style="border-radius:10px" alt="Wildfire Resource Management Environment Process">

## Environment Specifications

- Episode Length: 300 decisions, one per step, all agents end together
- Agent Count: 9 (one per watch tower, 3 × 3 grid, 350 units apart)
- Neighbour Count: 3 (nearest towers, fixed)
- Detection Range: 300 units
- Terrain Elevation Levels: 1–5 (terrain height multiplier from 8 to 30)

**Vector Observations (35)** - Stacks: 1 - Normalized: True
- Fire at the Tower (6): seeing fire, nearest burning tree relative position (2) and distance, approaching, threat $\theta$
- Own Resources (6): unallocated stock, own allocation at self and each neighbour (4), support at the own tower
- Wind (2): $\vec{w}(x, z)$ at the tower
- Weather (3): temperature, humidity, overcast at the tower
- Neighbours (3 × 6): present flag, relative position (2), seeing fire, threat, support

**Discrete Actions (4)**, all masked to the legal moves
- Branch 0 - Resource: Self (3): 0: No Action, 1: Add 0.1, 2: Take 0.1 Back
- Branch 1 - Resource: Neighbour 1 (3): 0: No Action, 1: Add 0.1, 2: Take 0.1 Back
- Branch 2 - Resource: Neighbour 2 (3): 0: No Action, 1: Add 0.1, 2: Take 0.1 Back
- Branch 3 - Resource: Neighbour 3 (3): 0: No Action, 1: Add 0.1, 2: Take 0.1 Back

## Tasks

- **0 - Main Task: Distribute Resources** - Station the resources where the threat is: all three reward terms. The agent's own terms pay its allocation in proportion to everyone's support at the tower, the collective term pays the team's.
- **1 - Subtask: Own Reward** - The same task with the own terms only (watch tower and neighbour performance); the shared term is off.
- **2 - Subtask: Team Reward** - The same task with the collective term only; every agent receives the same reward.

The two subtasks isolate the two halves of the reward, so they also serve as reward ablations of the main task.

## Rewards

Rewards are paid at every decision for the allocation the agents chose in the previous decision, against the fire after the fire step. The resources do not act on the fire; they only enter the reward.

- **Watch Tower Performance** - the performance of the agent's own tower, weighted by the resources the agent stationed there: $r^{\text{self}}_i = p_{o(i)}\, a_{i\,o(i)}$.
- **Neighbour Performance** - the performance of each of the three neighbouring towers, weighted by the resources the agent stationed there: $r^{\text{neighbour}}_i = \sum_{k \in N(i)} p_k\, a_{ik}$.
- **Collective Performance** - the mean performance of all nine towers, the same for every agent: $r^{\text{collective}} = \frac{1}{9} \sum_k p_k$.

with the tower performance $p_k = \theta_k s_k$, the support $s_k = \sum_i a_{ik}$ and the threat

$$\theta_k = \left(1 + \left(x_k \cdot \frac{1000}{270}\right)^5\right)^{-1/2}, \qquad x_k = \tfrac{1}{2}\, d_k / R \text{ if the fire approaches, else } \tfrac{1}{2} + \tfrac{1}{2}\, d_k / R,$$

where $d_k$ is the distance to the nearest burning tree within the detection range $R = 300$: $\theta_k = 1$ for an approaching fire at the tower, about 0.2 at the edge of the range or for a close fire that moves away, and about 0.04 for a distant receding fire. Each task divides its enabled terms by their largest possible step value $M$ and multiplies by $100/T$, so every return lies in $[0, 100]$.

| Reward term | Distribute Resources | Own Reward | Team Reward |
| --- | --- | --- | --- |
| Watch Tower Performance | 1 | 1 | 0 |
| Neighbour Performance | 1 | 1 | 0 |
| Collective Performance | 1 | 0 | 1 |
| $M$ | 10 | 9 | 1 |

The bound of 100 would need all nine agents' resources on one tower facing an approaching fire at the tower, so practical returns stay well below it. Left alone, the fire burns 64% of the forest within an episode on level 1 and 90–98% on levels 2–5, with two to four fire starts.

## Environment Parameters

- `terrain_elevation`: 1–5
- `task`: 0 Distribute Resources, 1 Own Reward, 2 Team Reward
- Optional: `episode_length` (300), `detection_range` (300), `neighbour_observations` (1), `support_coupling` (1; off, the own terms use $\theta_k$ instead of $p_k$), `reignite` (1), `fire_spread` (1), `wind_spread` (1), `slope_spread` (1), `burn_duration` (10), `fire_radius` (2), `reward_scale` (100), `reference_policy` (0 agent, 1 random, 2 rule-based, 3 no-op)
