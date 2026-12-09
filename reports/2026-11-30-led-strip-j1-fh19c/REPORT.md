# Hirose FH19C-10S-0.5SH(10) — 2026-11-30

This is the Cube LED strip's J1 (BS-FX-101). It replaces the JAE FA1010SA1-R8000, which LCSC does not stock. The FH19C
adds a latch (flip-lock) and comes from domestic stock: LCSC **C598004**, 3,715 in stock on 2026-11-30, JLC Extended.

| | |
|---|---|
| Symbol | `Connector_KSL:FH19C-10S-0.5SH(10)`: pins 1–10, plus 11/12 = metal fittings (MP), the same convention as AFC01-S10FCA-00 |
| Footprint | `Connector_KSL:FPC-SMD_10P-P0.50_Hirose-FH19C-10S-0.5SH` |
| 3D model | `Connector_KSL.3dshapes/FPC-SMD_10P-P0.50_Hirose-FH19C-10S-0.5SH.step` (drawn in FreeCAD from the catalogue drawing) |
| Datasheet | `${KSL_ROOT}/datasheets/FH19C-10S-0.5SH_10.pdf`: Hirose FH19C/FH19SC catalogue, Sep 2018, 12 pages, English |

## Sources
All figures come from the Hirose FH19C catalogue (datasheet above):
- **Connector dimensions (p.3, 10S row):** A 7.0, B 4.5, C 5.57, D 6.35. Body 2.5 deep, contact leads 0.5 (+0.15), actuator lip (0.5). Height 0.9 ±0.1 including the contact leads. Actuator opens 130° to (1.6).
- **Recommended PCB land (p.5, 10P row):** contacts 0.3 ±0.05 × 0.8 ±0.05 at 0.5. Metal fittings 0.8 tall, J 6.1 / K 6.9, so 0.4 wide at ±3.25. 3.3 ±0.05 from the contact pads' outer edge to the fitting pads' outer edge.
- **Recommended FPC (p.5):** L 5.5 ±0.05, conductors 0.35 ±0.03, exposed 2.5 ±0.3, 0.2 ±0.03 thick, stiffener 3.5 min.
- **Polarizing mark:** marks contact 1 (p.3 top view).

![land](datasheet_FH19C_land_p5.png) ![side](datasheet_FH19C_side_p3.png)

## Footprint
![fp](fp_FPC-SMD_10P-P0.50_Hirose-FH19C-10S-0.5SH.png)

- **Orientation:** mouth at −y, contacts (lead side) at +y. Pin 1 at +x (the silk dot), matching the polarizing mark with the part turned mouth-up.
- **Pads:** taken straight from the recommended land.
- **Fab outline:** body ±3.5 × (−1.5 … +1.0), actuator lip −2.0 … −1.5.
- **Courtyard:** 0.25 around every feature. The wide part covers the body and fittings (±3.75, −2.25 … +1.25). The narrow part covers the contact pads (±2.65 to +1.9). It is a full courtyard, not trimmed: the lead end is narrower because only the contacts are there.

## Symbol
![sym](sym_FH19C-10S-0.5SH_10.png)

## 3D model
![iso](3d_iso_FPC-SMD_10P-P0.50_Hirose-FH19C-10S-0.5SH.png)

The model is drawn from the p.3 drawing, origin at the footprint origin, z up from the board:
- **Insulator:** with the FPC slot (C 5.57, 2.15 deep at the mouth, 0.20–0.50 above the board for the 0.2 FPC on the bottom contacts).
- **Closed actuator:** with its 0.5 lip.
- **Contacts:** 10 contact tails (0.2 × 0.55 × 0.15).
- **Fittings:** 2 metal fittings.
- **Bounding box:** x ±3.5, y −1.5 … +2.0, z 0 … 0.9.

Internal contact shapes are simplified and the model carries no colours.

## Checks
- **Pad fixture DRC:** each pad on its own net, kicad-cli, `drc_*.json`. 0 `shorting_items`, 0 `padstack_invalid`, 0 unconnected. The only finding is the fixture board's default 0.8 mm silk-text minimum against the 0.6 reference, the same as the other KSL connectors.
- **`datasheets.py verify`:** FH19C-10S-0.5SH(10) is OK. Verdict `en`, MPN found in the PDF, 12 pages, 0 CJK.
- **`check_models.py`:** units, transform and seating all OK for this footprint. The 8 violations in the run are all pre-existing on main, in other parts.
- **`check_nda.py --scope all`:** clean.
- **In use:**
  - `LED_Strip_Cube_Receptacle` (Blackstar-Cube): DRC with schematic parity 0, ERC 0.
  - Raph's checks: 0 FAIL. Position check: the contact at x 5.0 − 0.5(k−1) meets FPC conductor k.
  - The J1 courtyard is fully inside the real board outline.

## Checked / assumed / not checked
- **Checked:** pad sizes and positions against p.5, pin-1 side against the p.3 polarizing mark, model placement (gate), the datasheet.
- **Assumed:** FPC plane height in the slot (≈0.35 centre, used only by the Cube mechanical model, not by this part). The internal contact shape in the 3D model.
- **Not checked:** a physical sample. The open-actuator sweep envelope is drawn as (1.6) in the catalogue, not toleranced.
