# I2C D-Pad PCB

This repository contains a KiCad project for a small PCB that hosts a 4-way "D-Pad" button set (four directional buttons plus a center "OK" button).

## Overview

- The board is designed to mount a 5-button D-Pad assembly sourced from AliExpress: https://www.aliexpress.com/item/1005001594194930.html
- A PCF8574 I/O expander is used to provide the button inputs over an I2C interface, allowing the D-Pad to be connected to a microcontroller or SBC using only two signal lines (SDA/SCL) plus power and ground.
- The project includes the KiCad schematic and PCB, as well as a footprint, schematic symbol, and a 3D model for the D-Pad.

<img width="931" height="418" alt="image" src="https://github.com/user-attachments/assets/1ca16882-4d7a-47e3-afa0-b75ff3f4334b" />


## Files Included

- KiCad project files (.kicad_pro), schematic (.sch), PCB layout (.kicad_pcb), symbol (.kicad_sym).
- Footprint and 3D model for the D-Pad button set are embedded in the PCB file.

## Origin

- The design was originally created in Altium and later imported into KiCad.

## Assembly & Usage

-  The address pins of the PCF8574 have 0Ω jumpers to strap them high or low; for each address line populate one of the two stapping jumpers.

## Status

- The board has been built and tested successfully.

## References

- D-Pad product listing: https://www.aliexpress.com/item/1005001594194930.html
