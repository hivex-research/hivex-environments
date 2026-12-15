# HIVEX: Aerial Wildfire Suppression Environment

Three firefighting planes drop water on three fires on a forested island. A plane refills by crossing the shoreline and empties its load in one drop that wets every tree along a strip ahead of it; the fire is a cellular automaton driven by wind, slope, temperature, humidity and cloud cover that, left alone, burns 57–88% of the forest within an episode. The reward mixes the plane's own extinguishing with the forest saved, so the team return is the percentage of the forest saved; wasted drops, border crossings and fire near the village are penalised. Three fronts and a refill cycle of 200–300 steps make the task an allocation problem: three planes that all fly to the same front lose the other two fires. Each plane observes its two nearest teammates, the nearest burning tree, a coarse 8 × 8 fire map and its own top-down camera.

## Environment Features and Process

<img src="../../docs/images/AWS_desc.jpg" width="auto" style="border-radius:10px" alt="Aerial Wildfire Suppression Environment Features">

<img src="../../docs/images/AWS_process.jpg" width="auto" style="border-radius:10px" alt="Aerial Wildfire Suppression Environment Process">

## Environment Specifications

- Episode Length: 3000 steps, a decision every 5 steps (600 decisions)
- Agent Count: 3 (1–12 in the agent-count study)
- Neighbour Count: 2
- Fires: 3 ignition points, fire step every 25 agent steps
- Arena: 1500 × 1500, an island with a water girdle and a village
- Terrain Elevation Levels: 1–5

**Vector Observations (90)** - Stacks: 1 - Normalized: True
- Local Position (2): $\vec{p}(x, y) / 750$
- Heading (2)
- Holding Water (1)
- Wind Direction (2)
- Village (3): relative position (2) and distance
- Nearest Burning Tree (4): present, relative position (2), distance
- Fire Map (64): burning fraction of the trees in each 8 × 8 cell of the island
- Neighbours (2 × 6): present, relative position (2), heading (2), holding water; zero-padded

**Visual Observations (42 × 42 × 3)** - Stacks: 1 - Normalized: True
- Downward Pointing Camera: RGB; burning trees red, wet trees cyan, dead trees black

**Continuous Actions (1)**
- Steer Left/Right: $[-1, 1]$, 5 degrees per step

**Discrete Actions (1)**
- Branch 0 - Drop Water (2): 0: Do Nothing, 1: Drop Water; masked unless the plane holds water over land

## Tasks

- **0 - Main Task: Suppress the Fire and Protect the Village** - Three fires burn on the island; the planes refill at the water girdle, extinguish burning trees and may pre-wet forest to stop a front. The reward is one quarter own extinguishing and three quarters forest saved, with a penalty when the fire reaches the village.
- **1 - Subtask: Maximize Extinguished Burning Trees** - Own extinguished trees only; the ablation of the team term.
- **2 - Subtask: Maximize Preparing Non-Burning Trees** - Own prepared trees that later block an ignition attempt; wetting forest far from the fire earns nothing.
- **3 - Subtask: Minimize Time Fire Burning** - The main task's own term with the Fire Size term in place of Forest Saved: the smaller the fire at every step, the higher the return.
- **4 - Subtask: Protect Village** - The main task's terms with the village penalty raised to 100.
- **5 - Subtask: Pick Up Water** - Planes start empty; reach the water girdle.
- **6 - Subtask: Drop Water** - Drop the load on at least one tree.
- **7 - Subtask: Find Fire** - Come within 150 units of a burning tree.
- **8 - Subtask: Find Village** - Come within 150 units of the village centre.

## Rewards

All terms are fractions of the forest (trees divided by the number of trees at reset, $N_0$) and are multiplied by 100, so returns read as percentages of the forest. $T = 3000$ is the horizon, $I_t$ the trees newly ignited in step $t$, $E_{i,t}$ the burning trees agent $i$ extinguished in step $t$, $E_t$ their sum, and $P_{i,t}$ the wet trees prepared by agent $i$ that blocked an ignition attempt in step $t$.

- **Forest Saved** (team) - $r_{fs,t} = (E_t - I_t)/N_0 + 1/T$; over an episode it sums to $1 - B/N_0$, where $B$ is the number of trees that burnt or were still burning at the end.
- **Extinguished Trees** (own) - $r_{e,i,t} = 50\, E_{i,t}/N_0$, since a single plane's extinguished trees are a small fraction of the forest.
- **Protected Trees** (own) - $r_{p,i,t} = 50\, P_{i,t}/N_0$: pre-wetting counts only where it stops the fire.
- **Fire Size** (team) - $r_{fz,t} = (1 - 10\, F_t/N_0)/T$, where $F_t$ is the number of burning trees; a fire of a tenth of the forest zeroes the step reward.
- **Village Reached** (team, once per episode) - $-10$ when a burning tree is within 150 units of the village centre ($-100$ in Protect Village).
- **Crossed Border** - $-5$ when the plane leaves the arena; it respawns at the nearest point of the water girdle with an empty tank and is frozen for 120 steps.
- **Wasted Drop** - $-1$ for a drop that extinguishes no burning tree (off in Maximize Preparing Trees and in the sub-tasks).
- **Sub-task Event** - $+100$ when the sub-task's event occurs (water picked up, water dropped on at least one tree, a burning tree within 150 units, the village within 150 units), and $-100/T$ per step before it. The episode ends when every plane has completed the event.

Main task, with own-reward weight $\alpha = 0.25$:

$$r_{i,t} = 100 \left[ \alpha\, r_{e,i,t} + (1 - \alpha)\, r_{fs,t} \right] - 5\, \mathbb{I}(\text{crossed border}) - 1\, \mathbb{I}(\text{wasted drop}) - (1 - \alpha)\, 10\, \mathbb{I}(\text{village reached})$$

Fire: a burning tree ignites each live neighbour within 10 units once per fire step with probability 0.2 per factor that holds (downwind within 45°, uphill, temperature above 0.5, humidity below 0.5, overcast below 0.5), burns for ten fire steps and is then dead; a wet tree never ignites. A drop wets every live or burning tree within 30 units of the points 0, 20, 40 and 60 units ahead of the plane; burning trees among them count as extinguished, live trees as prepared.

## Environment Parameters

- `terrain_elevation`: 1–5
- `task`: 0 Suppress the Fire and Protect the Village, 1 Maximize Extinguished Burning Trees, 2 Maximize Preparing Non-Burning Trees, 3 Minimize Time Fire Burning, 4 Protect Village, 5 Pick Up Water, 6 Drop Water, 7 Find Fire, 8 Find Village
- Optional: `agent_count` (1–3, default 3), `fire_count` (3), `fire_step` (25), `fire_spread` (1), `own_weight` (0.25), `own_scale` (50), `wasted_drop_penalty`, `decision_period` (5), `neighbour_observations` (1), `visual_observations` (1), `fire_map` (1), `fire_observation_range` (0), `reference_policy` (0 agent, 1 random, 2 rule-based)
