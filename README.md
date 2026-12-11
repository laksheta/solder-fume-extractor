# Solder Fume Extractor

A compact desktop smoke collector built around a spare 120 × 120 mm fan. A removable activated-carbon pad sits on the intake grille. The fan pulls air from the solder joint and discharges it behind the unit.

![Desktop fan, grille, and carbon pad assembly](visuals/overview.svg)

**Parts budget** Rp27.400 before shipping if you reuse the fan, its working power setup, and scrap for the stand. Two optional stand brackets bring the total to Rp33.400–38.800. See the [Shopee bill of materials](bom/README.md) for parts and power options.

## Assemble the desktop unit

1. Confirm the carbon pad is at least 120 × 120 mm and trim it to the fan frame. A 130 × 130 mm pad leaves room to trim.
2. Place the metal grille flat against the fan intake. Verify airflow direction using the arrow on the frame. Feed a zip tie through each grille loop and matching fan mounting hole, then loop it around the outside corner. Tighten and trim the four ties. Keep the heads and tails outside the blade opening.
3. Clip the carbon pad to the outside of the grille so you can remove it separately. The grille holds the pad clear of the blades. Use a stable stand and guard the rear if its blades are accessible.
4. Use the power setup that already runs this fan, or check the fan label and connector before selecting a supply. Stand the fan upright with the pad facing the solder joint. Start about 3–5 cm from the joint, keeping the pad clear of the hot iron, and check that air moves away from your face.

The carbon-only build is a basic smoke and odor collector. For rosin-flux soldering, use effective local exhaust, and use HEPA filtration in bench-mounted units that return air to the room. [HSE solder fume guidance](https://www.hse.gov.uk/pubns/guidance/sr20.pdf)

## Project files

- [Visual overview](visuals/README.md)
- [Shopee bill of materials](bom/README.md)
- [Optional 12 V wiring reference](schematic/README.md)
- [LTspice simulation of the optional wiring](schematic/ltspice/README.md)
