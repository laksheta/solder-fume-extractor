# Solder Fume Extractor

A compact desktop smoke collector uses a spare 120 × 120 mm fan, a metal grille, zip ties, and a cut-to-fit activated-carbon foam pad. The fan pulls air through the pad and discharges it at the rear. Parts cost about **Rp27.400** before shipping if you reuse the fan and its power supply.

## Finished build

<img src="visuals/finished-build.jpg" alt="Side view of the finished extractor standing on a blue work mat" width="280">

*Zip ties hold the activated-carbon pad against the grille on the 120 mm fan.*

[<img src="visuals/demo-thumbnail.jpg" alt="Download the bench demo of the extractor beside a soldering iron" width="480">](https://github.com/laksheta/solder-fume-extractor/releases/download/finished-build/solder-fume-extractor-demo.mp4)

[Download the bench demo (MP4, 44 seconds)](https://github.com/laksheta/solder-fume-extractor/releases/download/finished-build/solder-fume-extractor-demo.mp4).

## Project files

- [Visual overview](visuals/README.md) of the fan, metal grille, and carbon pad assembly
- [Bill of materials](bom/README.md) with parts and Shopee links
- [Optional 12 V wiring reference](schematic/README.md) for the fan and its power supply
- [LTspice simulation](schematic/ltspice/README.md) of the optional fan wiring

[![Desktop fan, grille, and carbon pad assembly](visuals/overview.svg)](visuals/README.md)

## Assemble the desktop unit

1. Confirm the carbon pad is at least 120 × 120 mm and trim it to the fan frame. A 130 × 130 mm pad leaves room to trim.
2. Place the metal grille flat against the fan intake. Verify airflow direction using the arrow on the frame. Feed a zip tie through each grille loop and matching fan mounting hole, then loop it around the outside corner. Tighten and trim the four ties. Keep the heads and tails outside the blade opening.
3. Use separate zip ties to hold the pad against the outside of the grille. Loop them around the edges of the pad and grille so you can replace the pad without removing the grille. The grille keeps the foam clear of the blades.
4. Use the power setup that already runs this fan, or check the fan label and connector before selecting a supply. Set the fan upright with the pad facing the solder joint. Brace the frame if it rocks. Start about 3–5 cm from the joint, keeping the pad clear of the hot iron, and check that air moves away from your face.

The carbon-only build is a basic smoke and odor collector. For rosin-flux soldering, use effective local exhaust, and use HEPA filtration in bench-mounted units that return air to the room. [HSE solder fume guidance](https://www.hse.gov.uk/pubns/guidance/sr20.pdf)
