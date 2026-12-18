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

## 3D PCB views

<table>
<tr><th>Top view</th><th>Bottom view</th></tr>
<tr><td><img src="Images/3D-Top.png" alt="3D top view of the buck converter" width="480"></td><td><img src="Images/3D-Bottom.png" alt="3D bottom view of the buck converter" width="480"></td></tr>
</table>

Original KiCad 3D design screenshots show the board with the available component models. These are design renders, not photographs of a fabricated assembly.

## Schematic

![Buck converter schematic](Images/Schematic-Screenshot.png)

[View the vector schematic](Images/Schematic.svg)

## PCB layout

![All layers](Images/All-Layers.png)

| Top copper | Bottom copper |
|---|---|
| ![Top copper](Images/Top-Copper.png) | ![Bottom copper](Images/Bottom-Copper.png) |

### Individual PCB layers

| Top side | Bottom side |
|---|---|
| [Copper](Images/Top-Copper.png) | [Copper](Images/Bottom-Copper.png) |
| [Solder mask](Images/Top-Solder-Mask.png) | [Solder mask](Images/Bottom-Solder-Mask.png) |
| [Paste](Images/Top-Paste.png) | [Paste](Images/Bottom-Paste.png) |
| [Silkscreen](Images/Top-Silkscreen.png) | Not included in original screenshots |

- [All PCB layers](Images/All-Layers.png)
- [Vector PCB layout](Images/PCB-Layout.svg)

## Files

- [KiCad source files](KiCad-Files/)
- [Schematic-generated BOM](Documentation/BOM.csv)

The 2 A rating is a design target, not a measured result. The schematic uses a generic Zener symbol for the input transient-protection diode; confirm the intended TVS part and ratings before fabrication.
