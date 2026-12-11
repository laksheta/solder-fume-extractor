# Optional fan power circuit in LTspice

[Back to wiring and pin connections](../README.md)

This model illustrates the optional switched 12 V circuit using the ARCTIC P12 Pro as a reference load. The spare fan in the desktop build can use its existing compatible power setup.

[Open or download the editable .asc](fan-power.asc)

[![Schematic open in LTspice](screenshot.jpg)](screenshot.jpg)

## Run the simulation

Open the schematic in LTspice and click **Run**. Click a labeled wire to plot its voltage or a component to plot its current. The built-in measurements appear in **View → SPICE Error Log**.

A 36.36 Ω load represents a fan drawing 0.33 A at 12 V. The source and cable contribute a lumped 0.2 Ω. The switch closes at 20 ms.

Probe V(FAN) and I(Rfan). The run measures the loaded voltage and steady-state current at 80 ms. Use the physical build for starting current, PWM behavior and airflow.

## LTspice 26.2.1 reference run

The simulation measured 11.92 V at the fan and 328 mA at 80 ms.
