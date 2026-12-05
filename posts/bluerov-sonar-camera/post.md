---
title: "Sonar, a depth camera, or both: final results for BlueROV2 navigation with a recurrent PPO policy"
date: December 2026
summary: >
  A BlueROV2 learns to reach goals through generated obstacle scenes with a forward-looking sonar, a depth
  camera compressed by a frozen collision encoder, or both. Which sensors and which fusion work best, in which
  scene, measured on held-out test layouts.
findings:
  - "In complex 3D water (floating objects), sonar alone is as good as sonar + camera: 3.70 vs 3.51 goals per 5-goal sequence, not significant (p = 0.17); the camera alone is clearly worse (3.08, p = 4e-6 vs sonar) (@fig:floating)."
  - "Through walls with windows at different depths the camera is what makes the task solvable: success 4 % with sonar, 42 % with sonar + camera (+38 pp, p = 1e-24), 22 % with the camera alone (@fig:walls)."
  - "Gated attention over the sensor groups with 8 latent dims is the best fusion (55 % success on walls); concatenating all 64 latent dims is equal in seed 0 but not in seed 1 (@fig:fusion)."
  - "In the 2D pillar field the camera adds nothing: equal success (55 % each), goals per episode within 0.06 (@fig:pillars)."
  - "Training with 512 instead of 128 parallel environments improves the best architecture by +0.39 goals per episode and −10 pp collisions (p = 0.005 / 0.017), and best and final checkpoints agree (@fig:scaling)."
  - "An adaptive collision penalty lowers walls collisions only where the depth does not change (16–18 % vs 31 %) and costs 18 pp success on the full walls set; no run is collision-free."
---

## Results {#results}

All numbers below are from the held-out final test sets (@sec:data): 256 layouts per scene, each policy run
once per layout with its best checkpoint (selected on validation) and memory intact, unless a row says otherwise.
Differences are paired over the same layouts.

### 1. Best architecture in complex 3D water {#floating}

`floating_3d`: boxes, spheres and cylinders at every depth; the vehicle must reach 5 goals in a row. The fusion
for sonar + camera was picked on validation between the two best walls fusions (gated attention d8 beat concat
raw64 by +0.68 goals per episode, p = 2e-5); the camera-only policy uses concat because the attention encoder
needs the sonar group.

```figure
id: floating
type: vbar
tag: result 1
title: In floating 3D, sonar alone is as good as sonar + camera; the camera alone is worst
data: floating.csv
series: model
facet: panel
y: value
ylabel_column: ylabel
highlight: Sonar only
columns: 3
height: 210
source: "floating_3d_final256, 256 layouts, best checkpoint, memory intact"
caption: "Goals per episode out of 5, episodes that reach all 5 goals, and episodes that end in a collision."
```

| Comparison (A − B) | Δ goals / ep [95 % CI] | Δ all 5 goals | Δ collision |
|---|---|---|---|
| Sonar + camera (gattn d8) − sonar only | −0.19 [−0.46, +0.09], p = 0.17 | −5 pp, p = 0.25 | +4 pp, p = 0.40 |
| Sonar only − camera only | **+0.62** [+0.36, +0.89], p = 4e-6 | **+22 pp**, p = 7e-8 | **−20 pp**, p = 4e-7 |
| Sonar + camera (gattn d8) − camera only | **+0.43** [+0.16, +0.71], p = 0.002 | **+16 pp**, p = 1e-4 | **−16 pp**, p = 1e-4 |
| Gattn d8 − concat raw64 (both sonar + camera) | **+0.48** [+0.19, +0.78], p = 0.002 | **+14 pp**, p = 0.003 | **−12 pp**, p = 0.01 |

The forward-looking sonar already sees the obstacles that matter in this scene, so the camera latent adds
input without adding information the policy can use. Final checkpoints agree (sonar 3.57, sonar + camera 3.41,
camera 2.80 goals per episode).

### 2. Effect of the camera on walls {#walls}

`walls_3d_deep`: walls with one window each, at different depths, plus clutter. The sonar fan is flat, so it
cannot tell where a window is vertically; the camera can. These three runs share the R24 reward and curriculum
and fuse by concatenation (concat d8, 2000 iterations).

```figure
id: walls
type: vbar
tag: result 2
title: Through walls at changing depths, the camera makes the task solvable
data: walls_camera.csv
series: model
facet: panel
y: value
ylabel_column: ylabel
highlight: Sonar + camera
columns: 3
height: 210
source: "walls_3d_deep_final256 and walls_3d_deep_dz0_final256 (no depth change), 256 layouts each, best checkpoint"
caption: "Success (goal reached without collision or timeout) on the full walls set and on walls without depth change, and the collision rate on the full set."
```

| Comparison (A − B) | Δ success, walls | Δ success, no depth change | Δ collision, walls |
|---|---|---|---|
| Sonar + camera − sonar only | **+38 pp** [+32, +45], p = 1e-24 | **+24 pp**, p = 6e-9 | +13 pp, p = 0.002 |
| Camera only − sonar only | **+18 pp**, p = 4e-11 | **+12 pp**, p = 0.002 | +20 pp, p = 7e-6 |
| Sonar + camera − camera only | **+20 pp**, p = 4e-7 | **+12 pp**, p = 0.003 | −7 pp, p = 0.12 |

The sonar-only policy almost never gets through (4 %): it mostly times out in front of a wall (collisions 35 %,
success 4 %, the rest timeouts). The camera turns those timeouts into attempts: more successes and also more
collisions. Both sensors together are best; neither alone is enough.

### 3. Best fusion architecture {#fusion}

Same walls task and reward, sonar + camera, 1500 iterations; only the fusion encoder and the latent size change.

```figure
id: fusion
type: bar
tag: result 3
title: Gated attention over the sensor groups, with 8 latent dims, is the best fusion
data: fusion.csv
label: method
value: value
unit: "%"
highlight: Gated attention, d8
source: "walls_3d_deep_final256, seed 0, best checkpoint"
caption: "Success on the walls test set. The zero-residual design (a frozen sonar policy plus a camera branch) diverged during training and is not shown."
```

| Comparison (A − B) | Δ success, walls | Δ success, no depth change | Δ collision, walls |
|---|---|---|---|
| Gattn d8 − concat raw64, seed 0 | +2 pp, p = 0.59 | 0 pp, p = 1 | +2 pp, p = 0.58 |
| Gattn d8 − concat raw64, seed 1 | **+15 pp**, p = 2e-4 | **+16 pp**, p = 7e-5 | +14 pp, p = 8e-4 |
| Gattn d8 − concat d8 (R24) | **+14 pp**, p = 0.002 | **+9 pp**, p = 0.01 | **−10 pp**, p = 0.02 |

Seed means (walls success): gated attention d8 49 % (55, 43), concat raw64 41 % (53, 28). Gated attention is
also the better floating fusion (@sec:floating). It is not uniformly safe: its seed-1 run hit NaNs at
iteration 1401 (evaluated at 1300), and the same design with the full 64-dim latent is worse (42 %). Per-group
encoders without attention (modality, 19 %) are clearly worst.

### 4. Sonar vs sonar + camera in a 2D scene {#pillars}

`pillars_2d`: vertical pillars at constant depth, 5-goal sequences. Everything the camera sees, the horizontal
sonar fan sees too.

```figure
id: pillars
type: vbar
tag: result 4
title: In the 2D pillar field, the camera adds nothing
data: pillars.csv
series: model
facet: panel
y: value
ylabel_column: ylabel
highlight: Sonar only
columns: 3
height: 210
source: "pillars_2d_final256, 256 layouts, best checkpoint"
caption: "Best checkpoints: equal success, collisions within 4 pp."
```

Best checkpoints: sonar − sonar + camera = −0.06 goals per episode [−0.30, +0.20] (p = 0.62), 0 pp all-5-goals
(p = 1), −4 pp collisions (p = 0.36). Final checkpoints lean toward sonar (+0.30 goals, p = 0.01; −9 pp
collisions, p = 0.02). As expected for a 2D scene, the camera is redundant; one seed each.

### Near collision-free walls {#safe}

The best walls fusion (gated attention d8) retrained with an adaptive collision penalty (target 5 % collisions
per segment, penalty scale capped at ×1.5), otherwise the same reward:

| Walls, best checkpoint | Success | Collision | Success, no depth change | Collision, no depth change |
|---|---|---|---|---|
| Gated attention d8 (R24 reward) | 55 % | 38 % | 63 % | 31 % |
| + adaptive collision penalty | 38 % | 31 % | 63 % | **18 %** |

Paired: no depth change −13 pp collisions (p = 7e-4) at equal success; full walls −18 pp success (p = 3e-5),
−6 pp collisions (p = 0.14). The penalty helps where the window is at the vehicle's depth; with depth changes the
remaining collisions are the blind-spot kind (sinking or rising into a window edge the forward sensors do not
cover) and a larger penalty mostly makes the policy stop. Stronger variants during development (a vertical
blind-motion penalty and a wider slow-down zone) cut success to 12–15 % on walls validation. No run is
collision-free.

### Env scaling: 512 vs 128 training environments {#scaling}

The floating winner (sonar + camera, gated attention d8) retrained with 512 instead of 128 parallel environments,
everything else equal; evaluated at 128 like every other policy. 512 envs give 2.9× the samples per second on the
same A100 (CPU-bound); in the 7.5 h limit the run reached 1436 of 1500 iterations (~3.8× the samples of the
128-env run).

```figure
id: scaling
type: vbar
tag: env scaling
title: Four times the environments per update gives a better and more stable policy
data: scaling.csv
series: model
facet: panel
y: value
ylabel_column: ylabel
highlight: 512 envs
columns: 3
height: 210
source: "floating_3d_final256, sonar + camera gated attention d8, best checkpoint"
caption: "Same architecture, reward and curriculum; only the number of parallel training environments differs."
```

| 512 − 128 envs | Δ goals / ep | Δ all 5 goals | Δ collision |
|---|---|---|---|
| Best checkpoints | **+0.39** [+0.13, +0.65], p = 0.005 | **+11 pp**, p = 0.01 | **−10 pp**, p = 0.02 |
| Final checkpoints | **+0.47** [+0.20, +0.73], p = 8e-4 | **+17 pp**, p = 1e-4 | **−18 pp**, p = 8e-5 |

With 512 envs, best (3.90) and final (3.88) are equal, while every 128-env run lost ground after its best
checkpoint. The scaled policy is the best floating policy overall (3.90 goals, 59 % all-5, 39 % collisions);
vs sonar only at 128 envs it is +0.20 goals (p = 0.16), so part of the sonar-vs-camera tie at 128 envs is
likely noisy small-batch training of the larger input. This is one run per setting; whether sonar-only gains as
much from 512 envs was not tested.

### Memory {#memory}

The GRU memory matters in every scene. Resetting the hidden state every 16 steps costs, for the best checkpoints:
floating sonar + camera −0.29 goals (p = 0.02), floating sonar −0.28 (p = 0.03), pillars sonar −0.55 goals and
+25 pp collisions (p = 2e-10), walls gated attention −23 pp success (p = 1e-9). The other two ablations
(`zero_random`, occasional hidden-state resets at random steps, and `none:noise`, sensor noise on) change
results by only a few points.

## Method {#method}

### Vehicle, sensors and policy {#policy}

The simulated vehicle is a standard BlueROV2 (6 thrusters, 457 × 338 × 254 mm) in Isaac Sim / MarineGym.
The policy sees the goal (relative position), its own velocity and attitude, and up to two sensor groups:

- **Sonar:** a forward-looking sonar (FLS, warp ray-cast), reduced to 18 features (sector minima and a
  time-to-collision estimate).
- **Depth camera:** a forward depth image passed through a frozen Deep Collision Encoder (DCE, after Kulkarni &
  Alexis), a β-VAE trained to reconstruct collision images. Its 64-dim latent mean μ is the camera feature, either
  the 8 most informative dimensions (per-dim standardised, ×0.2; "d8"), 16 ("d16") or all 64 ("raw64").

The actor is a GRU (128 units) after a fusion encoder; the critic is privileged (true obstacle state) and only
used in training. Training is PPO, 128 parallel environments, 64 steps per iteration, 1500 iterations
(≈ 12 M steps) unless stated otherwise.

**Fusion designs** (the encoder before the GRU):

| Fusion | What it does |
|---|---|
| `concat` | all features concatenated, one MLP |
| `gated_attn_noinln` | one token per sensor group, multi-head self-attention across groups, a learned softmax gate weighs the groups |
| `modality_noinln` | one small encoder per sensor group, outputs concatenated |
| `zero_residual` | a trained sonar-only policy plus a camera branch initialised to zero |

### Scenes and curriculum {#scenes}

Three generated scene families (route first: free routes are drawn, then objects are placed away from them, so
every layout is solvable):

- `pillars_2d`: vertical pillars, constant depth, sequences of 5 goals.
- `floating_3d`: floating boxes, spheres and cylinders at all depths, sequences of 5 goals.
- `walls_3d_deep`: consecutive walls with one window each, at different depths, plus clutter; one start → goal.

A per-environment curriculum moves each env between 11 difficulty levels (fewer / smaller objects, shorter goal
segments, wider and better aligned windows at level 0): one level up after a good episode, one down after a
failure. Evaluation layouts are never part of the curriculum.

```figure
id: curriculum
type: image
tag: curriculum
title: Curriculum levels 0, 0.5 and 1 for each scene
columns: 1
clips:
  - {src: img/curriculum_floating_3d.png, label: "floating_3d"}
  - {src: img/curriculum_pillars_2d.png, label: "pillars_2d"}
  - {src: img/curriculum_walls_3d_deep.png, label: "walls_3d_deep"}
caption: "Level 0 (left) to the evaluation distribution (right)."
```

### Reward {#reward}

Progress along the layout's free route (straight line where there is none), a termination penalty of 80 on
collision, a clearance penalty inside 0.5 m, a speed penalty near objects (slow-down 0.8 m, stop 0.2 m), a small
penalty for moving where no sensor looks, timeout −40, success +50. The collision-free walls run adds an adaptive
collision penalty: the termination and clearance weights are multiplied by a scale that moves toward 5 %
collisions per segment after every iteration (capped at ×1.5).

## Data discipline {#data}

- **Validation:** `*_seq64` / `walls_3d_deep_sel64` pick the best checkpoint during training; `*_test256` and
  `walls_3d_deep_{test256,dz0_test256}` (256 layouts each) made every decision (fusion winner, reward settings,
  seeds).
- **Test:** four fresh sets built for this report with new seeds (9001–9004), 256 layouts each, not evaluated
  before the final policies existed: `floating_3d_final256`, `pillars_2d_final256`, `walls_3d_deep_final256`,
  `walls_3d_deep_dz0_final256` (walls without depth change). **Every number in Results comes from these.**
- Each policy is evaluated once per layout: `policy_best.pt` (selected on validation) and the final checkpoint.
  Differences are paired over identical layouts (bootstrap 95 % CI; McNemar for success and collision rates;
  Wilcoxon for goals per episode).

## Limitations {#limits}

- **Single seeds** except the two best walls fusions (2 seeds each). The floating and pillars sonar-vs-camera
  comparisons, the collision-penalty run and the 512-env run are one run each; the differences we call ties are
  ties at this sample size, not proofs of equality.
- **Unequal training lengths.** The R24 camera-effect runs trained 2000 iterations, the fusion and final runs
  1500. Four runs hit the wall-time limit before 1500 (sonar-only floating ~1415, pillars sonar ~1480, concat
  raw64 floating ~1480, 512 envs 1436); their "final" checkpoint is the last saved one (iteration 1400). One
  fusion run (gated attention d8, seed 1) hit NaNs at 1401 and is evaluated at 1300.
- **Late collapse at 128 envs.** Best checkpoints beat final ones in most 128-env runs (entropy keeps falling,
  two runs diverged). The 512-env result suggests this is small-batch noise, but it was measured once.
- **Collisions are not solved.** 31–49 % of the best walls / floating policies' episodes still end in a collision. Many walls
  collisions happen while changing depth next to a window edge outside both sensors' field of view; the adaptive
  penalty only helps where no depth change is needed.
- **Camera-only fusion.** The attention / modality encoders need the sonar group, so camera-only always uses
  concatenation; the camera-only vs sonar + camera gap includes the fusion difference.
- **Simulation only.** Isaac Sim / MarineGym physics, a ray-cast FLS model and a simulated depth camera; no
  sensor noise in training beyond the configured model, no currents.
