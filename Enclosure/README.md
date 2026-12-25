# Speaker enclosure, concept 2

Concept only. Nothing here is ready to fabricate. Overall size 275 x 136 x 109 mm (width, height, depth), plus 6 mm feet.
Live 3D model: https://claude.ai/artifact/GujN4gTPCb5i8Y1L7tq6Vv

Changes from concept 1: no grille, so the drivers are fully exposed, with a flat off-white front, light grey ends and orange mute button and feet. The concept 1 STEP and pictures are kept for comparison.

- The drivers sit 1.2 mm behind the front face. Nothing protects the cones.
- A 1 mm gap between each driver rim and the front sheet needs a thin foam ring, so the metal cannot buzz.
- Four M3 x 12 screws on the front hold the wrap. The rest are M3 x 8.

## Parts

| Part | Process |
|---|---|
| Wrap: front, top and bottom from one sheet, two bends, 1.5 mm 5052 aluminium | Laser cut, bend |
| Rear panel, 2 mm aluminium, flat | Laser cut |
| Heat bracket from the TDA7297 tab to the wrap, 2 mm aluminium, one bend | Laser cut, bend |
| Two sound chambers, front frame, button caps | 3D print, PETG |
| Rear gaskets, feet | 3D print, TPU |

The chambers fit a 180 mm printer. The front frame is 246 mm long, so it needs a 256 mm bed or a split.

## Volume

Dayton CE81PF-8, from the spec sheet in `Drivers`: $F_s = 97$ Hz, $Q_{ts} = 0.81$, $V_{as} = 0.998$ L, $X_{max} = 2.7$ mm.

$$Q_{tc} = Q_{ts}\sqrt{1 + \frac{V_{as}}{V_b}} \qquad f_c = F_s\,\frac{Q_{tc}}{Q_{ts}}$$

$Q_{ts}$ is already above 0.707, so no sealed box is maximally flat. The choice is between bass extension and cone travel.
Calculated for one driver at 5 W into 8 ohm, no stuffing, half space:

| Net volume per driver | $Q_{tc}$ | Peak | $f_3$ | Peak travel at 5 W |
|---|---|---|---|---|
| 0.93 L | 1.17 | +1.9 dB | 107 Hz | 2.7 mm |
| **1.24 L (this concept)** | **1.09** | **+1.5 dB** | **102 Hz** | **2.95 mm** |
| 1.7 L | 1.02 | +1.1 dB | 98 Hz | 3.2 mm |
| 1.9 L | 1.00 | +1.0 dB | 97 Hz | 3.3 mm |

- The net volume is measured from the model, with the driver, posts and bosses subtracted.
- A vented box reaches 50 to 60 Hz on paper, but at 5 W the cone travels about 5 mm or more near 50 Hz, twice $X_{max}$, and a 20 mm port runs above 40 m/s in 2 L or more.

## Board STEP files

`STEP/Speaker Amp V5 Square.step` and `STEP/Audio Visualizer V3.step`, exported from the KiCad boards. Origin is the lower left corner of each board.

- The STEP models of the buttons, USB-C connectors and TDA7297 sat in the wrong place compared with KiCad's own render. The offsets were corrected in a temporary copy. The board files are unchanged.
- F1, F2, U6 and U7 may lack accurate models. C16 is drawn 10 mm tall, and a real 2200 uF 16 V part is probably taller.
