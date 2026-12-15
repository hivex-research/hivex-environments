# HIVEX: Ocean Plastic Collection Environment

Three vessels collect floating plastic from a shared Perlin-noise pollution field of 1500–2000 pieces, drawn anew every episode. A vessel accelerates and steers and picks up every piece it touches; its reward is its own and the team's mean collection per step, and leaving the arena or colliding with another vessel costs $-100$ and freezes it for the rest of the episode. The field is depletable, so vessels that sweep the same patch collect less than vessels that spread out; each observes its two nearest teammates and sees them in its 25 × 25 grid sensor.

The rule-based controller collects about 330 pieces per vessel on the main task.

## Environment Features and Process

<img src="../../docs/images/OPC_desc.jpg" width="auto" style="border-radius:10px" alt="Ocean Plastic Collection Environment Features">

<img src="../../docs/images/OPC_process.jpg" width="auto" style="border-radius:10px" alt="Ocean Plastic Collection Environment Process">

## Environment Specifications

- Episode Length: 2000 steps (Plastic Collection, Group Up), 500 (Find Highest Polluted Area, Avoid Plastic); a decision every 5 steps
- Agent Count: 3 (1–6 in the agent-count study)
- Neighbour Count: 2 (nearest)
- Arena: 200 × 200, about 1500–2000 pieces of plastic from a Perlin-noise density map
- Levels: none; the arena varies only through the procedurally generated pollution field

**Vector Observations (20)** - Stacks: 2 - Normalized: True
- Local Position (2): $\vec{p}(x, y) / 200$
- Direction (2)
- Speed (1): $|\vec{v}| / 32$
- Frozen (1): 1 after a crash
- Neighbours (2 × 3): present flag, relative position (2) in the vessel frame
- Plastic Density (8): pieces within 25 units in eight sectors around the vessel, / 100

**Visual Observations (25 × 25 × 2)** - Stacks: 2 - Normalized: True
- Grid sensor with cells of 2 units; channels: plastic, vessel

**Discrete Actions (2)**
- Branch 0 - Throttle (2): 0: Do Nothing, 1: Accelerate
- Branch 1 - Steer (3): 0: Do Nothing, 1: Turn Left, 2: Turn Right

## Tasks

- **0 - Main Task: Plastic Collection** - Three vessels collect as much plastic as possible from one shared, depletable field without leaving the arena or colliding. The shared field makes it a resource-contention problem; the reward, three quarters of which is the team's collection, makes it a credit-assignment problem.
- **1 - Subtask: Find Highest Polluted Area** - A single-vessel skill: reach and stay in the densest pollution. The vessels interact only through collisions.
- **2 - Subtask: Group Up** - A team goal: bring every vessel within 15 units of the team's centroid. Any crash fails the episode for the whole team.
- **3 - Subtask: Avoid Plastic** - A single-vessel skill: keep moving without touching plastic. The vessels interact only through collisions.

## Rewards

Rewards are paid at every time step. A crash (leaving the arena or colliding with another vessel) costs $-100$ once and freezes the vessel in place for the rest of the episode; it then receives no further own reward. Plastic is counted in pieces.

- **Plastic Collection** - $r_i = 0.25\, c_i + 0.75\, \bar{c}$: the pieces the vessel picked up in this step, mixed with the team mean. The episode return is 0.25 times the vessel's own collection plus 0.75 times the team's mean collection, minus 100 per crash.
- **Find Highest Polluted Area** - $r_i = n_i / T$ with $T = 500$: the number of pieces within 25 units of the vessel, so the episode return is the mean density the vessel experienced. Plastic is not collected.
- **Group Up** - $r_i = (m_{t-1} - m_t) + (M_{t-1} - M_t) + 100 \cdot \mathbb{I}(M_t < 15)$: potential-based shaping on the mean $m$ and the maximum $M$ distance of the vessels to their centroid, plus 100 once when every vessel is within 15 units of the centroid, which ends the episode. The shaping terms telescope over the episode, so they cannot be farmed.
- **Avoid Plastic** - $+1$ per unit of distance moved and $-1$ per piece of plastic touched; plastic stays in the field.

Vessel dynamics: a throttle action adds 2 units/s to the vessel's speed in every physics step (0.02 s) against a linear drag of 3 s⁻¹, giving a steady speed of about 32 units/s; a steer action applies a torque of 300 against an angular drag of 10. Decisions are taken every 5 steps and repeated in between.

## Environment Parameters

- `task`: 0 Plastic Collection, 1 Find Highest Polluted Area, 2 Group Up, 3 Avoid Plastic
- Optional: `agent_count` (1–3, default 3), `arena_count` (1), `episode_length`, `own_reward_weight` (0.25), `collision_penalty` (100), `spawn_spread` (200), `neighbour_observations` (0/1), `reference_policy` (0 agent, 1 random, 2 greedy), `seed`
