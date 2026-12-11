# Solder Fume Extractor

A tilting desktop hood that pulls solder smoke through a removable carbon pad with a 120 mm Arctic P12 Pro fan. The hood accepts a short, low-restriction duct for exhausting outdoors.

![Project overview](visuals/overview.svg)

**Parts budget** Rp61.500–119.500 for the base build, before shipping and tools. See the BOM for price sources and options.

## Project files

- [LTspice simulation](schematic/ltspice/README.md) with an editable schematic, screenshot, and reference measurements
- [Bill of materials](bom/README.md) with quantities, prices and purchase links
- [Wiring schematic](schematic/README.md) with pin connections and checks
- [Visual overview](visuals/README.md) with its full-size drawing

## First build

Build this first. The base budget reuses the Arctic fan. The same circuit works with a dedicated 12 V fan of the same model.

1. Cut the filter slot to the actual pad size. Make the holder removable and seal the gap around the pad so air goes through it.
2. Mount the fan with the airflow arrow pointing away from the joint. Fit finger guards where the blades are accessible, add strain relief, and place the hood on its tilt stand.
3. Check the unplugged wiring and confirm the jack polarity with a meter. Power the fan and use a thin strip of tissue at the work position to check pull direction while keeping the strip clear of the blades.
4. Aim the intake to carry the plume away from your face. For regular indoor work, route the outlet outdoors and recheck capture with the duct attached. Keep the solder joint close to the hood and the hood clear of the hot iron.

A carbon pad is a replaceable prefilter for this prototype. A tissue test checks flow direction only. Use effective local exhaust for routine soldering. [HSE solder fume guidance](https://www.hse.gov.uk/pubns/indg248.htm)
