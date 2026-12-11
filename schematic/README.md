# Optional 12 V wiring reference

[Back to Solder Fume Extractor](../README.md) · [Bill of materials](../bom/README.md)

The desktop build reuses the existing power setup if it already runs the spare fan reliably. Check the spare fan's label and connector before buying or wiring a replacement supply.

This reference shows a 12 V ARCTIC P12 Pro four-pin fan connected to a center-positive barrel jack via an optional latching on/off switch. It applies to that fan and connector. Verify the manufacturer's pinout for any other fan.

[![Open full-size optional 12 V wiring schematic](wiring.svg)](wiring.svg)

[Run the LTspice reference model or view its screenshot](ltspice/README.md)

## Connections

| From | To | Notes |
| --- | --- | --- |
| J1 center (+12 V) | SW1 → F1 pin 2 | +12 V switched |
| J1 sleeve | F1 pin 1 | DC return |
| F1 pin 3 | Open | Tachometer |
| F1 pin 4 | Open | PWM input. Verify fan starts with this pin open. |

## Wiring checks

- Follow the keyed connector and the manufacturer pinout. Insulate unused tachometer and PWM wires separately. The P12 Pro is rated 12 V and 0.33 A. [ARCTIC P12 Pro specifications](https://www.arctic.de/media/f4/9f/31/1750412251/Spec_Sheet_P12_Pro_EN.pdf#page=2)
- Choose a supply that matches the fan voltage and provides sufficient current. Confirm plug size and polarity. If adding the switch, put it in the positive lead.
