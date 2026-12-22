# Front ramp and removable wheel modules

A variant of the OOMWOO One. It starts from the Fusion 360 release of 11 December 2026 (`Top_Assembly_121126.f3z`) and changes three things:

1. **Front ramp:** in a straight approach, 20 and 25 mm thresholds now meet a slope instead of a vertical face.
2. **Wheel modules:** each drive wheel sits in its own carrier, held by three screws.
3. **Top layout:** the LiDAR no longer collides with the battery and the main board, and the phone no longer cuts through the enclosure top.

> **CAD only, made with AI, and not yet reviewed in detail by a person. Nothing here has been printed or driven.** This is not the standard OOMWOO One, which lives in [`fusion360/`](../fusion360). Climbing, traction, spring force, strength and print tolerances are all untested.

![Front section before and after](images/front-section.png)

Overall height stays at 95 mm and floor clearance at 10 mm.

## 1. Front ramp

In the release, a 20 mm threshold hits the vertical front of the caster housing, and a 25 mm threshold hits the bumper skirt.

| Threshold | First contact in the release | First contact here | Wheel droop needed |
|---|---|---|---|
| 10 mm | caster housing, 28.7° | same | 0.4° |
| 15 mm | caster housing, 28.7° | same | 2.5° |
| 20 mm | caster housing, **90°** | new ramp, 53.8° | 5.5° |
| 25 mm | bumper skirt, **90°** | new ramp, 53.8° | 9.3° |

Contact angles are measured from the floor, for a straight approach on a level floor with the wheels not drooped. *Wheel droop needed* is the smallest downward swing of the drive wheels that keeps the tail off the floor and the base plate off the threshold until the wheels reach it. The travel limit is 12°.

What changed:

- `Plate`: the front edge becomes a 50.6° ramp that ends at radius 169.3 mm, 26.0 mm above the floor. A 53.8° filler covers the front of the caster housing.
- `Bumper Skirt`: the lip that hung down is gone. The underside moves from 23.3 to 27.6 mm above the floor, and the skirt is now a flat 2 mm part.
- The bought caster is not cut or moved. It still turns through 360° and comes out downwards.

![Underside before and after](images/underside.png)

What it costs, and what it does not solve (approach angles are measured from straight ahead, which is 0°):

- **The caster roller is steeper than the ramp.** After first contact the roller meets the edge at 64° (10 mm), 66° (15 mm), 68° (20 mm) or 69° (25 mm). In the release the first two are the same, and the other two thresholds never get as far as the roller. Without friction, that takes a push of about 2.1 to 2.6 times the load on the roller.
- **The side brush still blocks diagonal approaches from the right.** Between about 19 and 70°, thresholds higher than about 12 mm end up against the vertical side of its hub and coupler. This range is for a level body. Tilt while climbing can shift its ends by several degrees. Sometimes the hub is the first contact, for example at 34 to 55° with a 20 mm threshold. A 25 mm threshold meets the ramp first, then slides down onto the hub. The hub is the same in the release.
- **The bumper no longer feels obstacles between 23.3 and 27.6 mm high.** Up to 26.0 mm they meet the slope. From 26.0 to 27.6 mm they stop the body at a vertical edge, unnoticed. In the release, obstacles of 17.2 to 23.3 mm stop the body unnoticed.
- **The ramp sits close behind the bumper.** With the bumper pressed in fully (5.5 mm), the ramp edge is only 0.2 mm behind its front face.
- **The wheels must droop while climbing, not before.** If they already hang more than 2.6° on a level floor, a 25 mm threshold meets the short vertical edge of the ramp.
- **The filler is only 0.15 mm ahead of the caster housing.** A print error of 0.2 mm could expose a thin vertical band again. Printed base down, two flat undersides of the filler (19.7 mm² each) also start without support.
- **Some shallow diagonals get steeper.** At about 5 to 19°, some thresholds between 18 and 22 mm now meet about 54° instead of 30°, for example 20 to 22 mm at 10°. From the left at about 9 to 17°, a corner of the cliff sensor cover sticks out up to 0.39 mm in front of the ramp.
- **A turned caster is steeper.** With the caster turned 60 to 300° away from straight ahead, 10 and 15 mm thresholds meet its housing at 44 to 80°, as in the release.

## 2. Removable wheel modules

In the release, only the hidden older `Base` and `Wheel Box Cover` bodies have places for the wheel pin, spring and drop switch. The new flat base has none.

![Inside before and after](images/inside.png)

- The wheel box from `Base` becomes a separate carrier, left and right. Three M3x8 screws hold it to heat-set inserts in `Plate`.
- The wheel cover comes back, thinned to 1.2 mm, because it carries the spring hook and the drop switch holes.
- Two M1.6 screws and a tapped steel plate hold each drop switch.
- `Spacer` and the enclosure top (`Bucket`) are cut to fit.
- With the phone, LiDAR tower, bumper and enclosure top off, a module lifts straight up. Unplug the motor and the switch first.

In CAD the wheel, gearbox and motor swing from 0 to 12° without touching the carrier, cover, plate, spacer or enclosure top. The smallest gaps are 0.11 mm (gearbox to `Plate`) and 0.18 mm (motor to carrier), both at 12°. A printed part may need more.

## 3. Top layout

| Overlap in the release | Volume | Here |
|---|---|---|
| LiDAR and battery | 3,020 mm³ | 5.1 mm gap |
| LiDAR and main board | 2,025 mm³ | 2.45 mm gap |
| Phone and enclosure top | 26,021 mm³ | opening with two support ledges |

The LiDAR and its tower move back by 33 mm. The phone moves back by 28 mm and up by 1.5 mm. In Fusion, the main brush slide joint now has limits of -6 and +1 mm, so the brush cannot be dragged into the parts above it.

**Side effect:** towards the rear, the phone now covers the lowest 1.5 mm of the flat LiDAR window. The effect on scanning is unknown.

## Changes to the bill of materials

Printed parts: two wheel carriers and two wheel covers are new. Bought parts:

| Part | Quantity | Use |
|---|---|---|
| M3x8 socket head screw, ISO 4762 | 6 | wheel carriers to `Plate` |
| M3x6 countersunk screw | 10 | wheel covers, five each. The release has one hidden copy of this screw model |
| M3x5.7 heat-set insert, not modelled | 6 | in 4.0 mm holes, 6.7 mm deep |
| M1.6x10 countersunk screw | 4 | drop switches |
| Steel plate, 12.25 x 5.34 x 2 mm, two M1.6 threads | 2 | drop switches |
| Insulating film, thinner than 0.3 mm, not modelled | 2 | board side of each steel plate, material not chosen yet |

**Hazard note:** the battery, charging and motor driver circuits are not changed. Each steel plate sits 0.3 mm from the drop switch board, so its board side must be insulated.

## Files

| File | Contents |
|---|---|
| `STEP/oomwoo-one-front-ramp-wheel-modules.zip` | the whole robot as one STEP file, about 93 MiB unpacked |
| `STEP/plate.step`, `STEP/bumper-skirt.step`, `STEP/spacer.step`, `STEP/enclosure-top-bucket.step` | the four release parts that changed |
| `STEP/wheel-carrier-left.step`, `STEP/wheel-carrier-right.step`, `STEP/wheel-cover-left.step`, `STEP/wheel-cover-right.step`, `STEP/drop-switch-nut-plate.step` | wheel module parts |
| `parameters.csv` | the Fusion user parameters that were added or changed, with their values |

All STEP files use the coordinates of the top assembly, in mm. The floor is at Z = -5 and the front of the robot is +Y. Rows in `parameters.csv` that say "Bottom Z" use the `Bottom` document, where every Z value is 5 mm lower and the floor is at -10.

**Fusion source:** the `.f3z` with the full top assembly is in [this release](https://github.com/mikbalarikan/oomwoo-cad/releases/tag/front-ramp-wheel-modules-2026-12-22) on the contributor's fork. It is not in this folder, because this repository keeps large Fusion archives in releases.

Names that start with `TE` or `te_` are additions by Türkişi Engineering, some in Turkish: *Teker Tasiyici* is the wheel carrier, *Teker Kapagi* the wheel cover, *Somun Plakasi* the nut plate, *Vida* a screw, *Baglanti Elemanlari* the group of M3 screws and *Anahtar Baglantisi* the drop switch mounting. *Basit* means simplified: the M3x8 screws have no thread or hex socket.

## Still open, already in the release

These were not touched:

- The dust bin, filter and fan overlap `Plate` and `Spacer` by about 34,000 mm³, and the fan does not fit the current height.
- The dust bin overlaps the main brush.
- The side brush motor overlaps the main board and the enclosure top.
- The cliff sensor overlaps the bumper skirt.
- When pushed in, the bumper reaches the front IR receivers after 3.2 mm of its 5.5 mm travel.
- Cables, a battery door and a phone retainer are not modelled.

## How it was made

Claude Code with Claude Opus 5.6 edited the model in Autodesk Fusion 2707.1.23. Separate AI sessions then measured the result again and reviewed it. **No person has reviewed the geometry in detail yet.**

## Credits and license

- **Base design:** OOMWOO One by Maker's Pet, Apache-2.0. The wheel carriers and covers are derived from its `Base` and `Wheel Box Cover L` bodies.
- **Bought parts:** models come unchanged from the release. [`lib/`](../../../lib) lists sources for some of them. There is no source note for the Dreame parts, the fans, the `camsense_x1` LiDAR, the JGA25-310 motor, the 608 bearing, the cliff sensor or the OV2640 camera.
- **Changes:** Türkişi Engineering, under the same [Apache-2.0 license](../../../LICENSE).
