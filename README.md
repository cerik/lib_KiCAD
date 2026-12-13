# KiCAD libraries

Shared symbol / footprint / 3D library for **every** board in `microduck-3Board`.
A part is defined once, here; project folders no longer carry their own copy.

## Layout

| Path | Contents |
|---|---|
| `Symbols/Library_Pollen.kicad_sym` | Pollen Robotics symbols (upstream, KiCad 9/10 format) |
| `Symbols/MD_BATT.kicad_sym` | MD-BATT-01 board symbols |
| `Symbols/MD_HUB.kicad_sym` | MD-HUB-01 board symbols |
| `Symbols/MD_IMU.kicad_sym` | `LSM6DSV16X` (MD-IMU-01) |
| `Symbols/Library_Vendor.kicad_sym` | third-party vendor symbols (`AO4435`, `CN3302`, `HY2120`) |
| `Footprints/Lib_Pollen.pretty` | Pollen Robotics footprints (upstream) |
| `Footprints/MD_CONN.pretty` | Microduck connectors, test pads, mounting features |
| `Footprints/MD_BATT.pretty` | MD-BATT-01 footprints |
| `Footprints/MD_HUB.pretty` | MD-HUB-01 footprints |
| `LCSC_parts/` | `easyeda2kicad` symbols, footprints and 3D shapes |
| `3d_models/` | shared STEP models; board specific ones under `3d_models/MD_<BOARD>/` |
| `Docs/`, `Templates/` | images, drawing sheet template |

## How the projects use it

Each project defines two **project variables** in its `.kicad_pro`
(`Project -> Project Variables`):

```
KICAD_USER_LIB   = ${KIPRJMOD}/../lib_KiCAD
KICAD_USER_3DMOD = ${KIPRJMOD}/../lib_KiCAD/3d_models
```

and links the libraries with those variables.

`fp-lib-table`

```
(fp_lib_table
  (version 7)
  (lib (name "Library_Pollen")(type "KiCad")(uri "${KICAD_USER_LIB}/Footprints/Lib_Pollen.pretty")(options "")(descr "Pollen Robotics footprints"))
  (lib (name "LCSC_parts_lib")(type "KiCad")(uri "${KICAD_USER_LIB}/LCSC_parts/easyeda2kicad.pretty")(options "")(descr "LCSC / easyeda2kicad footprints"))
  (lib (name "MD_CONN")(type "KiCad")(uri "${KICAD_USER_LIB}/Footprints/MD_CONN.pretty")(options "")(descr "Microduck connectors / mechanical"))
  (lib (name "MD_BATT")(type "KiCad")(uri "${KICAD_USER_LIB}/Footprints/MD_BATT.pretty")(options "")(descr "MD-BATT-01 parts"))
  (lib (name "MD_HUB")(type "KiCad")(uri "${KICAD_USER_LIB}/Footprints/MD_HUB.pretty")(options "")(descr "MD-HUB-01 parts"))
)
```

`sym-lib-table`

```
(sym_lib_table
  (version 7)
  (lib (name "Library_Pollen")(type "KiCad")(uri "${KICAD_USER_LIB}/Symbols/Library_Pollen.kicad_sym")(options "")(descr "Pollen Robotics symbols"))
  (lib (name "LCSC_parts_lib")(type "KiCad")(uri "${KICAD_USER_LIB}/LCSC_parts/TLV320AIC3104.kicad_sym")(options "")(descr "LCSC symbols"))
  (lib (name "Vendor")(type "KiCad")(uri "${KICAD_USER_LIB}/Symbols/Library_Vendor.kicad_sym")(options "")(descr "Third-party vendor symbols"))
  (lib (name "MD_IMU")(type "KiCad")(uri "${KICAD_USER_LIB}/Symbols/MD_IMU.kicad_sym")(options "")(descr "Microduck IMU symbols"))
  (lib (name "MD_BATT")(type "KiCad")(uri "${KICAD_USER_LIB}/Symbols/MD_BATT.kicad_sym")(options "")(descr "Microduck battery-board symbols"))
  (lib (name "MD_HUB")(type "KiCad")(uri "${KICAD_USER_LIB}/Symbols/MD_HUB.kicad_sym")(options "")(descr "Microduck hub symbols"))
)
```

Footprints reference 3D models with `${KICAD_USER_3DMOD}/...` (shared models) or
`${KICAD_USER_LIB}/LCSC_parts/...` (easyeda shapes), so both variables must exist
when a board is opened - the project-level definition is enough, nothing has to be
set in KiCad's global preferences.

To use this library from a project **outside** this repository, also add
`KICAD_USER_LIB` and `KICAD_USER_3DMOD` in *Preferences -> Configure Paths*
(or `KICAD_USER_LIBRARIES_DIR` as shown in `Docs/img/user_paths.png`).

## Conventions

- **One copy per part.** Never copy a `.pretty` / `.kicad_sym` / `.step` into a
  project folder - add it here and reference it.
- Board specific parts go to `MD_<BOARD>.pretty` / `MD_<BOARD>.kicad_sym`,
  shared mechanical and connector parts go to `MD_CONN`.
- 3D models: `${KICAD_USER_3DMOD}/<part>.step`; board specific models live in
  `3d_models/MD_<BOARD>/`.
- Footprints and symbols must be in current (KiCad 8+) format; legacy files are
  upgraded with `kicad-cli fp upgrade` / `kicad-cli sym upgrade`.

## Deprecated footprints (kept for the older boards)

These EasyEDA-derived connectors are still referenced by `MD-HUB-01`. They are
**not** datasheet accurate (PH drill Ø1.00 vs JST's Ø0.7 <sup>+0.1/0</sup>, no F.Fab body,
courtyard smaller than the real housing) and have no 3D model. New designs must use
KiCad's `Connector_JST:JST_PH_B3B-PH-K_1x03_P2.00mm_Vertical` /
`JST_EH_B3B-EH-A_1x03_P2.50mm_Vertical` instead - see `Spec/ePH.pdf`, `Spec/eEH.pdf`
and the 2026-12-13 entry of `docs/CHANGELOG.md`.

| Part | Status |
|---|---|
| `MD_HUB:CONN-TH_B3B-EH-A-LF-SN` | deprecated, superseded by `Connector_JST:JST_EH_B3B-EH-A_1x03_P2.50mm_Vertical` |
| `MD_HUB:CONN-TH_B3B-PH-K-S` | deprecated, superseded by `Connector_JST:JST_PH_B3B-PH-K_1x03_P2.00mm_Vertical` |

## Known 3D gaps

| Part | Missing file |
|---|---|
| `MD-HAT-01` Y1 `Oscillator_SMD_Abracon_ASDMB-4Pin_2.5x2.0mm` | `${KICAD9_3DMODEL_DIR}/Oscillator.3dshapes/...` (model was dropped by KiCad 10) |

Drop the STEP file into the matching folder and the reference resolves without
touching any footprint.

Two former gaps are closed (2026-12-13):

- `QFN-28_4x4mm_P0.5mm` - KiCad ships no model for this package, so
  `3d_models/QFN-28_4x4mm_P0.5mm.step` is now generated here (body 4 x 4 x 0.85,
  28 leads 0.875 x 0.25 on 0.5 mm pitch, pin-1 marker).
- `MD_HUB:CAP-TH_BD8.0-P3.50-D0.5-FD` - the footprint now points at the official
  `${KICAD10_3DMODEL_DIR}/Capacitor_THT.3dshapes/CP_Radial_D8.0mm_P3.50mm.step`
  with `offset xyz -1.75 0 0` (the official model is built around its own pad 1,
  this footprint is centred between the two pads).

## Other known gaps

- `Vendor:AO4435` keeps its original default footprint field
  `Chromapi_FP:ao4435_SOIC127P600X175-8N`; that footprint library was never part of
  this repo (the part is not placed on `MD-HAT-01`).
- `Vendor:HY2120` (extracted from `pwr_supply_charge.kicad_sch`, `VDD`/`VSS` typed
  as `power_in`) and `Library_Pollen:HY2120` (upstream, `input`) are two variants of
  the same part. `MD-HAT-01` uses `Vendor:HY2120`; do not swap them without checking
  ERC.

## Upstream

Fork of [cerik/lib_KiCAD](https://github.com/cerik/lib_KiCAD) (Pollen Robotics).
