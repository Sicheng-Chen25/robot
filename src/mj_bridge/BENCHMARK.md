# Panda assembly benchmark

This ROS package exposes a MuJoCo Panda arm, parallel gripper, RGB-D camera and
product-level assembly scoring. A product YAML defines registered parts and their
target poses. Products with a recorded initial layout retain it; other products
use the seed to generate a repeatable loose-parts layout.

See the repository [installation instructions](../../README.md#installation),
[ROS interface table](../../README.md#connect-an-external-method) and
[Workbenchmark import commands](../../README.md#import-the-current-workbenchmark-dataset).

## Run an assembly

From the repository root, after installing dependencies:

```bash
source enter_sim_env.sh
colcon build --base-paths src/mj_bridge --packages-select mj_bridge --symlink-install
source enter_sim_env.sh
lego-bench run --product examples/products/traffic_light.yaml --seed 42 \
  --headless --executor oracle-baseline --connection-mode physics \
  --output-dir runs/traffic-light-42
```

The default `external` executor waits for an external controller. Choose
`oracle-baseline` explicitly to run the reference controller with simulated poses
and contact forces. Use a new output directory for each comparable experiment.

## Episode services

```bash
ros2 service call /mj_bridge/reset std_srvs/srv/Trigger '{}'
ros2 service call /mj_bridge/result std_srvs/srv/Trigger '{}'
ros2 topic echo /mj_bridge/benchmark_state
```

Assembly success requires every part to satisfy the pose tolerances. A failed
executor or expired episode cannot report success. Results include per-part
errors, completion, elapsed time, and observation and connection modes.

The `snap` mode uses contact-qualified grid alignment and simplified connections.
The `physics` mode disables these connections. Snap results do not validate
physical LEGO deformation or real-robot operation.

Run directories retain the product, initial manifest, scene, final state and
result locally under `runs/`.

## Planning and execution order

The planner removes blocks from the target in a feasible disassembly order,
checks 0°/90° gripper approaches and reverses the sequence for assembly. It
rejects duplicate IDs and overlapping targets. `grasp_spin_deg` is the gripper
direction in the finished-product frame; `grasp_offset_rad` is that direction
relative to the target block. A loose block's observed yaw plus this offset
determines the picking direction. These angles are not interchangeable with
the block's own target yaw.

Gripper clearance and support-chain scores are geometric heuristics. They do
not prove dynamic stability, whole-arm reachability or sufficient gripping force.
Search and alternative paths are bounded. A plan labeled `release_above_press`
releases above the target and then presses from the top; report it separately
from direct insertion.

`execution_phases.py` tracks the planned IDs through observation, approach,
grasp, lift, transfer, alignment/insertion, release, retreat and verification.
`reference_executor.py` drives the robot joints. Grasp approach permits one
bounded retreat and remeasurement for a small source disturbance. An unrecovered
failure stops progression and holds the measured joint positions. The controller
cannot skip release confirmation or proceed to final acceptance with blocks missing.
Contact handoff can release a block during insertion; the later release phase
still confirms the gripper is open and detached before retreat.

## Execution and success criteria

`physics` disables automatic attachment: blocks move through gravity, contact
and robot actuation. The `loose` profile uses hollow rigid bodies; `plastic`
adds compliant ribs, interference and friction. Plastic operation creates no
runtime welds and does not teleport blocks. These geometries are simulation
approximations, not manufacturer CAD or calibrated ABS material models. See the
[contact model](../../examples/products/workbenchmark/README.md#contact-model-and-coordinates).

The physical timestep is 0.5 ms. Commanded drive force is limited to 5 N per
finger and gripper target speed to 0.06 m/s. A command force limit does not bound
instantaneous collision-force peaks. Before closing, measured tool error must
be within 1 mm and 2°. Grasp and lift require actual load-bearing contact at
both fingers; loss of grasp stops execution. IK and joint segments screen
self-collision and arm/environment collision, with joint increments no larger
than 0.05 rad. This discrete screening and its bounded alternatives do not
guarantee continuous collision-free motion.

Execution stops when measured block, gripper or robot/environment/self-contact
penetration exceeds 0.5 mm. MuJoCo contact is a numerical soft constraint;
this threshold is an acceptance limit, not a guarantee of zero penetration.
Failures do not automatically relax targets, tolerances or material parameters.
Oracle pose corrections remain robot motions with grasp checks. Local recovery
replays and target-only stability diagnostics require a new complete execution
before they can count as assembly results.

Before retreat, each finger must reach at least 39.5 mm opening, move slower
than 2 mm/s and separate from the target by more than 0.1 mm for 80 ms. A timeout
or unobservable contact prevents retreat and the next block. Top pressing first
requires confirmed release, uses 0.25 mm steps over at most 4 mm and retains
3 mm total finger clearance. The empty gripper must settle before pressing
and reopen before retreat.

Seating requires actual supporting contact. If rib friction carries the load,
the alternative check requires a bottom gap below 20 µm and upward support
force of at least 80% of block weight, excluding gripper forces. Nominal height
alone is insufficient. Target and support blocks are awakened for contact
checks; an empty contact list from a sleeping body proves neither release nor support.

Plastic-mode acceptance requires all planned blocks, actual release, seating,
valid contact throughout execution and final pose errors within XY 1 mm,
Z 0.4 mm, tilt 3° and symmetry-aware yaw 8°. All blocks are awakened and
integrated for a further one second before the final check. A correct final
frame cannot override a failed contact or release constraint.

## Evaluation and reporting

Schema validation, nominal geometry audits, code tests, complete physical
execution and real-hardware validation are separate levels of evidence.
`generate` only builds a scene. `check_target_stability.py` initializes blocks
at their targets and diagnoses model stability; it does not execute assembly.
Neither these checks nor a valid grasp plan establishes robot task success.

Some historical catalog products have overlap, insufficient support or
incompatible layer spacing. `--skip-invalid-products` reports these separately;
it does not count them as successful executions. `--allow-invalid-product` is
for diagnosis. [Supported variants](../../examples/products/supported_variants/README.md)
are distinct targets with recorded changes and must be evaluated separately.
Missing results, timeouts and partial completion are not successes.

Compare identical task versions and hashes, initial layouts, seeds, observation
modes, connection/contact settings, robot bases, controller sources and time
budgets. Changed targets, block counts or tolerances define another experiment.
Report Oracle, RGB-D, snap, loose and plastic conditions separately. Importing
400 tasks does not establish 400 successful executions. Changing the seed does
not randomize a recorded layout, and directed samples do not provide an unbiased
estimate of whole-dataset success or random-layout robustness.

The [sample runner](../../README.md#import-the-current-workbenchmark-dataset)
uses Oracle / physics / plastic with robot base X=-0.05 m, isolated local ROS
domains and frozen source/input fingerprints. A fingerprint change invalidates
the run and stops later tasks. `--episode-timeout` bounds each episode;
`--deadline-utc` accepts an absolute timezone-aware deadline. The default
overall budget is four hours. Interrupts and deadlines stop dispatch and
terminate process groups started by the runner. Extra wall-clock budget does
not change the timestep, force limits or acceptance criteria.

Keep complete local `episode_manifest.yaml`, `assembly_plan.json`,
`phase_trace.json`, `actual_state.json`, `result.json` and execution logs;
the exact set varies by entry point. Sample `summary.json` distinguishes success,
failure and unexecuted tasks. `finished` means scheduling ended;
`fully_executed` means all selected tasks were attempted. Neither means all
succeeded. The report script independently checks inputs, source, final states,
contact, release and support, then writes `REPORT.md`, `episodes.csv` and
`evidence.json`. `--baseline` compares runs with identical sampled inputs and
seeds. Preserve timeouts and unfinished cases when comparing methods.

## Optional RGB-D perception

The optional GroundingDINO/SAM/FoundationPose adapter requires separately
installed model code, CUDA extensions and weights. Check the environment before
using it:

```bash
export FP_REPO=/absolute/path/to/FoundationPose
export SAM_CHECKPOINT=/absolute/path/to/sam_vit_h_4b8939.pth
python -m mj_bridge.benchmark_cli doctor \
  --backend groundingdino-sam-foundationpose
python -m mj_bridge.benchmark_cli perceive \
  --frame frame.npz --product examples/products/traffic_light.yaml \
  --output observations.json
```

`frame.npz` must contain RGB `uint8` data of shape H×W×3, depth in metres of
shape H×W with zero for missing values, a 3×3 intrinsic matrix `K` and a 4×4
optical-camera-to-world transform `camera_to_world`. Dependency failure does
not fall back to Oracle observations. The adapter uses rendered RGB-D to
identify source blocks; scoring independently reads the actual final state.
Real GPU closed-loop operation, same-color/same-type instance association and
visual tracking of held blocks require separate validation. Oracle contact
feedback results do not establish vision, learned-policy or real-robot performance.
Use one worker per GPU when evaluating the optional backend on a single GPU.
