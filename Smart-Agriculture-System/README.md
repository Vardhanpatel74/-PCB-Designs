# Smart Agriculture System PCB

KiCad 10 carrier board for an ESP32-based smart agriculture system, designed around soil monitoring, weather sensing and irrigation relay control.

## Hardware features

- ESP32 development board headers (two 19-pin sockets).
- 12 V input, polyfuse, SS34 diode and SMBJ15A TVS protection.
- External regulator input/output terminals.
- Dedicated headers for soil moisture, DHT11, rain sensing and relay interface.
- Power filtering capacitors and LED indicators.
- Two-layer PCB with labelled connectors.

## Design previews

![Schematic](Images/Schematic.svg)

![PCB layout](Images/PCB-Layout.svg)

| Top (3D view) | Bottom (3D view) |
|---|---|
| ![Top](Images/3D-Top.png) | ![Bottom](Images/3D-Bottom.png) |

## Files

- [KiCad source files](KiCad-Files/)
- [Schematic PDF](Documentation/Schematic.pdf)
- [PCB design PDF](Documentation/PCB%20Design.pdf)
- [Schematic-generated BOM](Documentation/BOM.csv)
- [Top copper](Images/Top-Copper.png) / [Bottom copper](Images/Bottom-Copper.png)

The board is a design portfolio project. Firmware, external modules, electrical test results and fabrication files are not included. Additional bare-board renders omit component models.
