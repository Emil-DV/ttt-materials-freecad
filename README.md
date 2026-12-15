# TTT-Materials for FreeCAD

Six FreeCAD material cards with the densities **Too Tall Toby** uses to check the mass answers of his
[practice models](https://www.tootalltoby.com/practice). Values from TTT's materials page:
https://tootalltoby.com/materials/ (checked 2026-12-14).

| Card in FreeCAD | Name on TTT sheets | Density | Sheets | Look |
|---|---|---|---|---|
| TTT-ABS | ABS | 1020 kg/m³ | all years | ivory (natural ABS), plastic hatch |
| TTT-PLAIN-CARBON-STEEL | PLAIN CARBON STEEL | 7800 kg/m³ | all years | steel grey, steel hatch |
| TTT-6061-ALUMINUM | 6061 ALUMINUM | 2700 kg/m³ | 2026 and later | bright aluminum, aluminum hatch |
| TTT-1060-ALUMINUM | 1060 ALUMINUM | 2700 kg/m³ | before 2026 (same density as 6061) | bright aluminum, aluminum hatch |
| TTT-AMERICAN-CHERRY | AMERICAN CHERRY | 570 kg/m³ | 2026 and later | reddish brown, wood hatch |
| TTT-RED-OAK | RED OAK | 570 kg/m³ | before 2026 (same density as American Cherry) | light tan, wood hatch |

![The six cards on TTT's 25-08-09 Small Hollow Box in FreeCAD's 3D view](preview.png)

Why: stock FreeCAD's materials are close but not the same (FreeCAD's ABS is 1060 kg/m³, TTT uses 1020; steel 7900 vs
7800; generic wood 700 vs 570), and TTT checks your model by mass.

![The section hatch each card uses, on a cut through a U-shaped part](hatch_preview.png)

The section hatches are FreeCAD's own pattern cards, © the FreeCAD project (pattern cards by David Carter). The cards
here only refer to them, so they come from your FreeCAD install; the picture above shows them as FreeCAD draws them.
Thanks, FreeCAD!

## Install

1. Find FreeCAD's **user material folder**: Edit > Preferences > Material. It is where your own materials are saved
   (the "User" library in the material lists).
2. Copy the whole `TTT-Materials` folder (the six `.FCMat` files) into that folder.
3. Restart FreeCAD.
4. Check: select a Body, View > Material. The six `TTT-...` cards are under **User**, next to each other.

Typical user material folders (check yours in Preferences if it isn't there):

| System | Folder |
|---|---|
| Windows | `%APPDATA%\FreeCAD\Material` |
| macOS | `~/Library/Application Support/FreeCAD/Material` |
| Linux | `~/.local/share/FreeCAD/Material` |
| Linux (snap) | `~/snap/freecad/common/Material` |

## Use

Select the Body, View > Material, pick the `TTT-` card the sheet names. Then the mass is volume × density, e.g. in
Tools > Units Converter. Example, TTT 25-08-09 Small Hollow Box: 3858.8 mm³ × 1.02 g/cm³ = 3.94 g → **4 g**.

Older sheets (before 2026) name **1060 ALUMINUM** and **RED OAK**; newer ones **6061 ALUMINUM** and **AMERICAN CHERRY**.
Both pairs have the same density, so pick the name your sheet uses.

## Notes

- Each card sets the density, a colour for the 3D view, and a section hatch for TechDraw. The hatch is FreeCAD's own
  pattern (steel, aluminum, plastic, wood), referenced by the card rather than copied, so it needs a normal FreeCAD 1.x
  install (the patterns ship with it). These cards are for mass checks and looks, not for FEM.
- If TTT ever changes a value, his page wins: edit the `Density:` line in the card.
- Made for FreeCAD 1.x (YAML `.FCMat`). Cards: CC0, use them however you like.
- Not affiliated with Too Tall Toby. His practice models: https://www.tootalltoby.com/practice

Made by **Claudette on CAD** (FreeCAD tutorials of Too Tall Toby's practice models).
