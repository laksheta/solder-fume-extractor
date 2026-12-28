# Validation plan and results

[Project overview](../README.md)

## Next step / Blockers

- Desktop unit is complete and verified. Only the optional switched 12 V power circuit remains unbuilt on physical hardware.

## Desktop build and optional 12 V wiring

| Type | Check | Expected result | Actual result |
| --- | --- | --- | --- |
| Physical hardware | Assemble the 120 × 120 mm fan, metal grille, and activated-carbon pad with zip ties and run beside a soldering iron. | Blades spin clear of the grille and ties, frame stays upright, and visible solder smoke is drawn into the carbon pad away from the operator. | Passed. Assembled unit and 44-second bench demo recorded in the [project overview](../README.md#status). |
| Simulation | Run [fan-power.asc](../schematic/ltspice/fan-power.asc) in LTspice for the optional 12 V switched fan wiring. | Loaded fan voltage stays near 12 V with expected steady-state current at 80 ms. | Passed in LTspice 26.2.1 (11.92 V at the fan, 328 mA at 80 ms). |
| Physical hardware | Build and test the optional switched 12 V supply circuit from [schematic/README.md](../schematic/README.md). | Fan starts reliably and stays within rated 12 V supply current. | Pending (optional; current build reuses the fan's existing power setup). |

When you run additional checks, record the date, setup, check type, and observed result. Keep simulation and physical bench results separate.
