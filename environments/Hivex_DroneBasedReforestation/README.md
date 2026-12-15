# HIVEX: Drone-Based Reforestation Environment

Three seed-pod drones replant six gaps cleared out of a forest, sharing one charging pad and a survey map. A drone drops one pod per decision, carries 20 pods and a battery for 500 steps, and recharges at the pad, which serves one drone at a time. Each cell has a site quality $q = v \cdot s$, a visible forest factor times a hidden soil quality that a drone reveals by passing within 15 units. The reward mixes own and team planting and survey, so the team return is the restored share of the viable quality plus a tenth of the surveyed share. Drones compete for the best cells and the pad, share what any drone has surveyed (a public good) and see their nearest teammates; two cameras show each drone the survey map and the ground below.

A rule-based controller that flies to the best known unplanted cell within battery range and plants on surveyed cells of quality 0.3 or more restores about 38–49% of the restorable quality, depending on the terrain level; a random policy restores less than 1%. For that controller on terrain level 3, the shared map is worth 9 points of restored area with three drones and 23 points with six.

## Environment Features and Process

The diagrams below show the pre-rework environment (no gaps, no survey map, no charging pad); the text on this page describes the current one.

<img src="../../docs/images/DBR_desc.jpg" width="auto" style="border-radius:10px" alt="Drone-Based Reforestation Environment Features">

<img src="../../docs/images/DBR_process.jpg" width="auto" style="border-radius:10px" alt="Drone-Based Reforestation Environment Process">

## Environment Specifications

- Episode Length: 2000 steps (Survey: 1000), a decision every 5 steps (400 decisions)
- Agent Count: 3 (1–9 in the agent-count study)
- Neighbour Count: 3 slots, nearest first, zero-padded (2 filled with three drones)
- Operating Area: radius 300 around the charging pad; six gaps of radius 40; planting cells of 5 × 5 units
- Drone: 20 units above the ground; 2.5 units and 5 degrees per step; battery 500 steps (+0.5 per unit climbed); 20 pods per sortie
- Charging Pad: landing zone of radius 25; serves one drone at a time for 100 steps (recharge and reload)
- Terrain Elevation Levels: 1–5

**Vector Observations (207)** - Stacks: 1 - Normalized: True
- Own State (11): position relative to the pad (2), heading (2), battery, pods left, distance and bearing to the pad (3), landed, ground height
- Local Maps (2 × 5 × 5): cells around the drone: surveyed unplanted quality; +1 cleared and unsurveyed, -1 planted
- Coarse Maps (2 × 8 × 8): over the operating area: best surveyed unplanted quality; unsurveyed share of the cleared cells
- Neighbours (3 × 6): present, relative position (2), heading (2), pods left; zero-padded

**Visual Observations (2 × 32 × 32 × 3)** - Stacks: 1 - Normalized: True
- Survey-Map Camera: orthographic, heading-up, 160 × 160 units (one pixel per cell); red: surveyed unplanted quality; green: 1 planted, 0.5 cleared and unsurveyed; blue: 0.4 forest; pad white, other drones blue
- Downward World Camera: the ground below the drone

**Continuous Actions (2)**
- Forward Speed: $[-1, 1] \mapsto [0, 2.5]$ units per step
- Turn: $[-1, 1]$, 5 degrees per step

**Discrete Actions (1)**
- Branch 0 - Drop Pod (2): 0: Do Nothing, 1: Drop Pod; masked unless flying with pods (Find Site: and over a gap); one pod per decision

## Tasks

- **0 - Main Task: Restore the Gaps** - Three drones with batteries and 20 pods per sortie share one charging pad and plant the gaps cleared out of the forest. The reward is one quarter the drone's own planted quality and three quarters the team's, as a share of the restorable quality, plus one tenth of the newly surveyed quality. The shared pad and planting cells make it a resource-contention problem, the team term a credit-assignment problem and the hidden soil an information-sharing problem.
- **1 - Subtask: No Battery** - The main task without the battery: drones still return to the pad to reload pods but never run out of energy, which isolates planting and routing from energy management.
- **2 - Subtask: Survey** - Drones carry no pods and are rewarded for the quality of the cells they survey first (0.25 own, 0.75 team); horizon 1000 steps. The scouting skill on its own.
- **3 - Subtask: Return Home** - Each drone starts 100–280 units from the pad, with a battery for 1.5 times the way home, and must reach the landing zone.
- **4 - Subtask: Find Site** - Each drone carries one pod and no pad is available: it must find a good site within one battery charge and plant the pod there. The drop is enabled only over cleared gap ground, which is visible from the air; the soil stays hidden.

## Rewards

Planting and survey terms are fractions of the restorable quality $Q$, the summed site quality of the viable cells at reset, and are multiplied by 100, so team returns read as percentages of the restorable area. $\Delta P_{i,t}$ is the site quality drone $i$ planted in step $t$, $\Delta S_{i,t}$ the summed quality of the cells it surveyed first (each cell counts once per team), $\Delta P_t$ and $\Delta S_t$ the sums over all drones.

- **Restored Area** (team) - $\Delta P_t / Q$; over an episode it sums to the restored fraction of the restorable quality.
- **Planted Quality** (own) - $\Delta P_{i,t} / Q$.
- **Surveyed Area** (own and team) - $w_s\, \Delta S_{i,t} / Q$ and $w_s\, \Delta S_t / Q$, with $w_s = 0.1$ in the planting tasks and $w_s = 1$ in Survey; adds at most 10 points to the team return in the planting tasks.
- **Wasted Pod** - $-0.05$ for a pod dropped on forest, ground outside the gaps, a non-viable cell or an already planted cell.
- **Forced Landing** - $-0.25$ when the battery runs out away from the pad; the drone loses its pods and is out for 600 steps. In Return Home and Find Site the drone's task fails instead.
- **Sub-task Event** - $+100$ when the drone reaches the landing zone (Return Home) and $+100\, q$ for the quality $q$ of the cell its single pod lands in (Find Site), with a step cost of $-100/T$ (Return Home) or $-10/T$ (Find Site) per step before the event.

Main task, with own-reward weight $\alpha = 0.25$ and survey weight $w_s = 0.1$:

$$r_{i,t} = \frac{100}{Q} \left[ \alpha \left( \Delta P_{i,t} + w_s\, \Delta S_{i,t} \right) + (1 - \alpha) \left( \Delta P_t + w_s\, \Delta S_t \right) \right] - 0.05\, \mathbb{I}(\text{wasted pod}) - 0.25\, \mathbb{I}(\text{forced landing})$$

Site quality: $q = v \cdot s$ if $v s \ge 0.25$, else 0, with the visible factor $v \in [0.3, 1]$ from the terrain height band and the distance to the nearest forest cell (the seed source), and the hidden soil $s = u^3$ for a uniform noise percentile $u$, so good soil comes in rare patches and about a quarter of the cleared ground is viable. In flight the battery falls by one step plus 0.5 per unit climbed; a drone within 25 units of the pad lands when it has no pods left or less than half charge.

## Environment Parameters

- `terrain_elevation`: 1–5
- `task`: 0 Restore the Gaps, 1 No Battery, 2 Survey, 3 Return Home, 4 Find Site
- Optional: `agent_count` (1–3, default 3), `own_weight` (0.25), `battery_steps` (500), `climb_cost` (0.5), `pods` (20), `charge_time` (100), `station_capacity` (1), `survey_radius` (15), `gap_count` (6), `gap_radius` (40), `soil_contrast` (1), `soil_gamma` (3), `q_min` (0.25), `shared_survey` (1), `neighbour_observations` (1), `visual_observations` (1), `decision_period` (5), `reference_policy` (0 agent, 1 random, 2 rule-based)
