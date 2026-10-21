# Workbenchmark example

This three-part task is imported from `ma-haha-hehe/Workbenchmark`, commit
`213acb19744607ca69ae285f205a851e7a78b7e2`.

The importer preserves the source parts, relative target geometry, layer spacing,
and recorded loose-part XY positions and yaw. It translates the finished layout
to the robot assembly origin and maps the initial Z coordinate to the simulated
table surface. The original task file remains in Workbenchmark.

Run it with the plastic contact profile:

```bash
python -m mj_bridge.benchmark_cli run --product examples/products/workbenchmark/tier2_task_001.yaml --seed 42 --connection-mode physics --contact-profile plastic --executor oracle-baseline --robot-base-x=-.05 --headless --output-dir runs/workbenchmark-example
```

The contact model is a simulation approximation, not measured material calibration.
See the [execution and acceptance criteria](../../../src/mj_bridge/BENCHMARK.md#execution-and-success-criteria)
and [current dataset import instructions](../../../README.md#import-the-current-workbenchmark-dataset).

## Contact model and coordinates

`hollow_plastic_clutch_v2` represents hollow blocks with compliant ribs, tube-wall
interference and 2 mm entry chamfers. Clutch resistance comes from contact and
friction, without runtime welds or resetting block poses. The default `loose`
profile remains a distinct hollow rigid-body model. Report the profiles separately.

| Plastic contact setting | Value |
|---|---:|
| Nominal rib/stud interference | 0.05 mm |
| Contact dimensions (`condim`) | 6, including torsion and rolling |
| Internal sliding friction | 0.3 |
| Torsional / rolling friction length | 0.001 m / 0.00005 m |
| Contact time constant / damping ratio | 0.03 s / 1 |
| Contact impedance (`solimp`) | 0.9 0.95 0.001 |
| Timestep | 0.5 ms |
| Solver / friction cone | Newton / pyramidal |

These are numerical contact settings, not Young's modulus or measured ABS
properties. Shell/table support and internal compliant contact are configured
separately. Softening the table or increasing allowed penetration changes the
experiment. The plastic configuration permits a 3600-second episode budget;
the general default is 600 seconds. A timeout records a resource limit rather
than proving that a structure cannot be assembled.

The hollow outer dimensions are 31.8×31.8 mm or 63.8×31.8 mm, leaving a nominal
0.2 mm gap between neighboring blocks. Stud pitch remains 16 mm. These dimensions
approximate manufacturing clearance; they are not measured manufacturer CAD.
The current importer explicitly maps source 20 mm layers to 19.2 mm simulation
layers, while the legacy adapter preserves its own source convention. Record
the importer and geometry version rather than combining their results.

Plastic mode may shift the fixed baseplate mounting by at most 8 mm on each
horizontal axis to align the first-layer stud grid. It records this in
`assembly_fixture.position_offset_xy_m` without moving the finished-product
target. A first layer that cannot share a stud grid is a configuration error;
replay must use the same mounting. The robot's `--robot-base-x=-.05` setting
separately shifts only the robot base. External MoveIt frames are not synchronized
to nonzero base offsets, so the CLI rejects that combination for `external`.
Neither adjustment proves that every source block is reachable.

The axial `scripts/check_plastic_contact.py` diagnostic fixes the lower block
and constrains the upper block to its insertion axis: it presses with 3 N,
removes that force, then increases pull force at 2 N/s up to 12 N. It diagnoses
seating and retention under those constraints; it does not measure real clutch
force or demonstrate free placement or complete robot assembly.
