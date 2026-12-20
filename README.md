# Ultimate Macro Pad

A 4-key macropad with MX Cherry Red switches, a 3D printed case and custom-colored keycaps, running QMK firmware on a Seeed Studio XIAO RP2040.

I switch between using my laptop on its own and plugged into a monitor with a separate keyboard, and that keyboard doesn't have my Mac shortcuts. I wanted a small, fully customizable pad that keeps them in one place. This was my first PCB, my first time soldering and my first time using QMK.

The original design was for a CNC aluminum case, but I switched to a 3D printed case so I could choose the colors. I also designed in a rotary encoder, but I made a mistake on that part of the PCB, so I cut it off and updated the CAD and firmware to match.

## Keymap

| Key | Shortcut | Action |
|-----|----------|--------|
| 1 | Cmd + Space | Spotlight |
| 2 | Cmd + S | Save |
| 3 | Cmd + Shift + Z | Redo |
| 4 | Cmd + Z | Undo |

The keymap is in `code/keymap.c`.

## Bill of Materials

| Item | Qty | Source | Price (USD) |
|------|-----|--------|-------------|
| Seeed Studio XIAO RP2040 | 1 | [Seeed Studio](https://www.seeedstudio.com/XIAO-RP2040-v1-0-p-5026.html) | $3.99 |
| Cherry MX Red switches | 4 | [Amazon](https://www.amazon.com/dp/B0FYRGWPGL) | $16.99 |
| Custom PCB (Gerbers in `PCBFiles/Gerber.zip`), including shipping | 1 | [JLCPCB](https://jlcpcb.com) | $5.30 |
| PLA filament for the case and keycaps | small amount | [Bambu Lab](https://us.store.bambulab.com/products/pla-matte) | ~$20 / spool |
| Double-sided tape | 1 roll | [Amazon](https://www.amazon.com/dp/B0DS5G73XQ) | $10 |
| **Total** | | | **~$56** |

Tools used: Bambu Lab A1 mini ([link](https://bambulab.com/en-us/a1-mini)), a soldering iron, and sandpaper or a hobby knife for any parts that need trimming to fit. The BOM is also in [`4 x 1 Macro Pad.csv`](4%20x%201%20Macro%20Pad.csv).

## Files

- `cad/ULTIMATE_MACRO_PAD WHOLE STEP.step` - full assembly
- `cad/ULTIMATE_MACRO_PAD.f3z` - Fusion 360 source
- `cad/` - STEP and STL for the case top, bottom and keycaps, plus Bambu Studio projects (`Case.3mf`, `Keys.3mf`)
- `PCBFiles/` - KiCad schematic, PCB and Gerbers
- `code/` - QMK keyboard definition (`keyboard.json`, `config.h`, `rules.mk`, `keymap.c`)
- `macropad_xiao_default.uf2` - compiled firmware

The keycap design is also on MakerWorld: https://makerworld.com/en/models/3021238-keyboard-switch-keycap#profileId-3394397

## Assembly

1. Order the PCB by uploading `PCBFiles/Gerber.zip` to JLCPCB.
2. Print the case and keycaps. I printed the top in yellow, the bottom in red, and alternated orange and white keycaps.
3. Solder the four switches and the XIAO to the PCB.
4. Secure the PCB in the bottom case with double-sided tape and fit the top over it.
5. Press on the keycaps.

## Flashing

1. Enter the bootloader: hold the B (boot) button, double-press R (reset), then release. You can also press a key mapped to `QK_BOOT` if one is set.
2. The XIAO shows up as a drive. Drag `macropad_xiao_default.uf2` onto it.

To build the firmware yourself, copy the `code` folder into your QMK keyboards directory and run `qmk compile`.

## Images

<img width="3024" height="4032" alt="Ultimate Macro Pad" src="https://github.com/user-attachments/assets/30aaed41-3164-4102-a66c-09e4a1a2319f" />

Render:

<img width="772" height="609" alt="Render" src="https://github.com/user-attachments/assets/d07890fd-b496-4d01-a7c0-d70b537a5a23" />

Schematic and routing:

<img width="616" height="336" alt="Schematic" src="https://github.com/user-attachments/assets/ce8d45ee-6165-46de-839e-254e78513400" />
<img width="446" height="719" alt="Routing" src="https://github.com/user-attachments/assets/b8750e4e-224d-4a0d-9501-a9fc8f7eef2e" />

PCB:

<img width="480" height="425" alt="PCB" src="https://github.com/user-attachments/assets/641d990c-ca42-4bf4-85e4-e5d110c7464d" />
