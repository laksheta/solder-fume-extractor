# Wiring schematic

[Back to Solder Fume Extractor](../README.md) · [Bill of materials](../bom/README.md)

The fan runs from a center-positive 12 V adapter via a latching on/off switch. J1 barrel and the fan ground share the return.

[![Open full-size wiring schematic](wiring.svg)](wiring.svg)

[Run the LTspice model or view its screenshot](ltspice/README.md)

## Connections

| From | To | Notes |
| --- | --- | --- |
| J1 center (+12 V) | SW1 → F1 pin 2 | +12 V switched |
| J1 sleeve | F1 pin 1 | DC return |
| F1 pin 3 | Open | Tachometer |
| F1 pin 4 | Open | PWM input. Verify fan starts with this pin open. |

## Wiring checks

- Follow the keyed connector and the manufacturer pinout. Insulate the unused tachometer and PWM wires separately. The P12 Pro is specified at 12 V and 0.33 A. [ARCTIC P12 Pro specifications](https://www.arctic.de/media/f4/9f/31/1750412251/Spec_Sheet_P12_Pro_EN.pdf#page=2)
- Choose the jack to match both the plug dimensions and polarity. Fit the switch in the positive lead.
