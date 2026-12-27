# Shared 3D models

> Organization: 3D models are stored flat in this folder by model/part name
> (no project-named subfolders). Imported EasyEDA/LCSC shapes are kept in
> `LCSC_parts/`. The notes below document the original CvmCalibrator models,
> which now live directly in this folder alongside the other boards' models.

Parametric, mechanically simplified STEP models for the two `CvmCalibrator` boards:

- `Calib_V_ref` — V reference source
- `Calib_I_ref` — I reference current source

The model files are assigned to every electrical footprint on both boards. Mounting holes and the
empty-reference pad on the I board deliberately have no component model.

## Files

- 37 custom STEP models in this folder (one file per unique package type; some package types are
  shared by both boards), including the I-board J5 `KDR-3.81-6P` spring terminal.
- 3 JST XH horizontal STEP models (S2B/S3B/S4B) copied from KiCad's standard `Connector_JST`
  library so the project library is self-contained. S6B was removed when I-board J5 was restored
  to KDR-3.81-6P.
- 1 LED_THT 3 mm right-angle through-hole LED standard model
  (`LED_D3.0mm_Horizontal_O1.27mm_Z2.0mm.step`) for the new LED6/LED7 indicators.
- `CvmCalibrator_3D_Library.csv` — footprint → model mapping, body dimensions, height, local
  origin, instance count and dimension/source note.

## Coordinate convention

Each custom model is generated in the footprint's local coordinate system, so it can be assigned
with `offset = (0, 0, 0)` and `rotation = (0, 0, 0)`. Model X equals footprint-local X, model Y is
the **negative** of footprint-local Y (KiCad 3D models are Y-up, while `.kicad_pcb` footprint
coordinates are Y-down), and model Z is up from the top copper. The center coordinates in the CSV
are the footprint-local values; the STEP geometry already contains those offsets.

The JST XH models are the standard KiCad models, aligned to the standard JST XH footprints.

## Height summary (top-side maximum)

| Board | Largest top-side envelope | Height |
|---|---|---:|
| `Calib_V_ref` | J1/J3/J4 vertical headers; four B0524S DC-DC modules | 11.5 mm (headers), 10.16 mm (modules) |
| `Calib_I_ref` | R13/R14 5 W resistors | 26.5 mm |
| `Calib_I_ref` | R27/R28 100 W power resistors (small body) | 16.0 mm |
| `Calib_I_ref` | J5 KDR-3.81-6P spring terminal | 18.2 mm |
| `Calib_I_ref` | RELAY1–RELAY5 HF46F | 15.3 mm |

See the CSV for every component type and the mechanical drawing/report for the full list.

## Important assumptions and verification items

1. **100 W power resistors (R27/R28)**: the supplied `Componets/功率电阻_1.webp` chart shows that
   the I-board footprint matches the **small-body 100 W** version: body 60 × 21 × 16 mm, side mounting
   flange, 44 mm mounting-hole spacing, overall pad/lug span 92.35 × 21 mm. The model was corrected
   to `POWER_RX24_100W_92x21x16.step` (height 16 mm). The large "大功率 100 W" version in the same
   chart is about 100 × 52 × 29 mm and does **not** match the current side-by-side layout. Confirm the
   purchased part against the small-body image before fabrication.
2. **RES-20W / RES-5W**: the footprint plans are 20 × 12 mm and 13 × 10 mm. Heights are conservative
   values based on typical 20 W and 5 W resistor bodies (15 mm and 26.5 mm). Confirm the exact
   manufacturer's body before final enclosure design.
3. **LED1–LED5 vs U5**: the 3D envelope check found the five 0603 LEDs inside the U5 DIP-switch
   body envelope. This is a pre-existing layout condition. Confirm whether the actual switch has a
   transparent/hollow body or whether these LEDs are DNP before fabrication. No other
   component-to-component envelope collision was found.
4. **H6–H9**: the four existing Ø4.0 mm holes in the I board align with the side mounting flanges
   of the 100 W resistors at 44 mm spacing. They are resistor mounting holes, not enclosure mounting
   holes. They are labelled `RX24` in the DXF and mechanical drawing.
5. **Connector types and orientation**: all field connectors are on the **right board edge, top
   side** and face +X. I-board J5 is the original **KDR-3.81-6P** spring terminal (upright body,
   wire entry to the right); all other field connectors are horizontal JST XH, DC005 or USB-C.
   J1/J3/J4 remain internal vertical headers and are intentionally not moved. The LED6/LED7
   right-angle 3 mm through-hole LEDs are also on the right edge/top side, facing +X.
6. **H5 relocation**: on the I board, H5 was moved from (192.695, 130.335) to (104.400, 200.000)
   to free the right-edge LED viewing area; it remains an M3 NPTH hole.
7. **I-board J5 KDR-3.81-6P**: restored from the original Altium footprint and the supplied Cixi
   Jiemin JM15EDGKDR-3.81 drawing (`KDR-3.81.pdf` / `KDR-3.81.webp`). The body is
   25.71 × 16.8 × 18.2 mm; the six wire entries and six red spring-release levers are both on
   the same front/outer (+Y model / +X board) face, with the red buttons above the round
   wire entries. It was shifted 4.3 mm down to clear LED6. The
   footprint courtyard gap to LED6/J2 is about 0.4/0.7 mm and the 3D-body gap is about
   0.9/1.2 mm. KDR-3.5 and KDR-5.08 were not used because their pitch does not match J5.
   Confirm the purchased terminal and the enclosure right-face opening against this model.

## Usage

Both project files define:

```text
KICAD_USER_3DMOD = E:/Work/Microduck_github/microduck-3Board/lib_KiCAD/3d_models
KICAD_USER_LIB   = E:/Work/Microduck_github/microduck-3Board/lib_KiCAD
```

Board footprints reference:

```text
${KICAD_USER_3DMOD}/<model>.step
```

The generated STEP assembly files (`*_board.step`) include the board, pads, tracks, zones and all
component models, and can be opened directly in a mechanical CAD package.
