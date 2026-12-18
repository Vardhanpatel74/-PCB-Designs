# 12 V to 5 V Synchronous Buck Converter

A power electronics design exercise using KiCad 10 and the Texas Instruments TPS56339DDC synchronous buck regulator, focused on component selection, power-stage layout and thermal-aware PCB routing.

## Design targets

| Parameter | Target |
|---|---|
| Input voltage | 12 V nominal |
| Output voltage | 5 V |
| Output current | 2 A continuous design target |
| Output power | 10 W |
| Inductor | 5.6 µH |
| PCB | Two copper layers |

## Design features

- Synchronous switching regulator for step-down power conversion.
- Input resettable polyfuse and transient protection footprint.
- Ceramic input/output filtering and bypass capacitors.
- Feedback network with 52.3 kΩ and 10 kΩ resistors.
- Copper pours and ground stitching vias for current return and heat spreading.
- Screw terminals and output status LED.

## Design previews

![Schematic](Images/Schematic.svg)

![PCB layout](Images/PCB-Layout.svg)

| Top (bare board) | Bottom (bare board) |
|---|---|
| ![Top](Images/Bare-Board-Top.png) | ![Bottom](Images/Bare-Board-Bottom.png) |

## Files

- [KiCad source files](KiCad-Files/)
- [Schematic-generated BOM](Documentation/BOM.csv)

The 2 A rating is a design target, not a measured result. The schematic uses a generic Zener symbol for the input transient-protection diode; confirm the intended TVS part and ratings before fabrication. Bare-board renders omit component models.
