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
| `Symbols/MD_CONN.kicad_sym` | shared connectors: `AMP2.0-2P_Horizontal` / `AMP2.0-2P_Vertical` / `CONN-TH_A2007WR-2P` / `EH2.5-2P_Horizontal` / `EH2.5-2P_Vertical` |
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
  (lib (name "MD_CONN")(type "KiCad")(uri "${KICAD_USER_LIB}/Symbols/MD_CONN.kicad_sym")(options "")(descr "Microduck connector symbols"))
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

## Removed 2026-12-13 (dead / bogus parts)

Cleaned after auditing every footprint against `Spec/ePH.pdf` / `Spec/eEH.pdf`
and against the 3D files that actually exist:

| Removed | Why |
|---|---|
| `MD_HUB:CONN-TH_B3B-EH-A-LF-SN` | superseded by `Connector_JST:JST_EH_B3B-EH-A_1x03_P2.50mm_Vertical`; 0 boards referenced it; its 3D model never existed |
| `MD_HUB:CONN-TH_B3B-PH-K-S` | same, replaced by `Connector_JST:JST_PH_B3B-PH-K_1x03_P2.00mm_Vertical` |
| `MD_CONN:MH_M2_Slot_8x3_45` | superseded by `MH_M2_2p3_NPTH`, unused |
| `MD_CONN:MH_M2_2.2_NPTH` | superseded by `MH_M2_2p3_NPTH`, unused |

17 dangling `(model ...)` blocks were also stripped (all in `Lib_Pollen.pretty`
plus `MD_CONN:HAT_J4_2x20_SMD_no_NPTH`): they pointed at `.wrl`/`.step` files
that never shipped, so the 3D viewer silently rendered nothing. Two EasyEDA
footprints were re-pointed to the `.step` files that do exist instead of being
stripped.

Result: **every `(model ...)` in this library now resolves** (127 references,
0 missing). 41 footprints have no 3D model on purpose - mounting holes, test
pads, solder pads and silkscreen logos.

## 3D model status

All references resolve as of 2026-12-13. Models that had to be created or
re-pointed:

- `QFN-28_4x4mm_P0.5mm` - KiCad ships no model for this package, so
  `3d_models/QFN-28_4x4mm_P0.5mm.step` is generated here (body 4 x 4 x 0.85,
  28 leads 0.875 x 0.25 on 0.5 mm pitch, pin-1 marker).
- `MD_HUB:CAP-TH_BD8.0-P3.50-D0.5-FD` - points at
  `${KICAD10_3DMODEL_DIR}/Capacitor_THT.3dshapes/CP_Radial_D8.0mm_P3.50mm.step`
  with `offset xyz -1.75 0 0` (the official model is built around its own pad 1,
  this footprint is centred between the two pads).
- `MD-HAT-01` Y1 `Oscillator_SMD_Abracon_ASDMB-4Pin_2.5x2.0mm` - KiCad 10 dropped
  this model; the footprint now uses the identical-size
  `Oscillator_SMD_SeikoEpson_SG210-4Pin_2.5x2.0mm.step` (2.5 x 2.0 mm, 4 pads).

## EasyEDA conversion leftovers

The `CAP-TH_BD8.0-P3.50-D0.5-FD` footprint carried four `zone` objects that the
EasyEDA importer created from filled silk regions. They kept **absolute page
coordinates** (x 133-142, y 99-105), but KiCad treats every graphic inside a
footprint as **relative to the footprint origin** - so the parts were offset by
a whole footprint position and travelled with the component while staying far
away from it (one showed up as a stray `+` cross, another as a `)` crescent ~140 mm
off). Removed on 2026-12-14; the footprint is now 8.25 mm wide instead of 145.8 mm.

When importing footprints from EasyEDA, always check for `(zone ...)` blocks
inside the `.kicad_mod` and delete them.

## Self-built footprints: source and confidence

Everything in this library was drawn by hand or imported from EasyEDA, so it is
**not** backed by a vendor library. Verified against a source (datasheet or a
KiCad-official equivalent) on 2026-12-14:

| Footprint | Source | Status |
|---|---|---|
| `MD_BATT:CONN-TH_A2007WR-3P` | JST PH B3B/S3B (Spec/ePH.pdf) | pad 1.3 x 1.75, drill **0.75** (was 1.0, out of spec), pitch 2.0 |
| `MD_CONN:AMP2.0-3P_Vertical` | JST PH B3B-PH-K-S envelope | body 4.5 x 7.9, drill 0.75, 3D = official B3B step (rotate 270) |
| `MD_CONN:AMP2.0-3P_Horizontal` | **copy of KiCad official `JST_PH_S3B-PH-K_1x03_P2.00mm_Horizontal`** (2026-12-14) | pads 1/2/3 at x = 0/2/4, 1.2 x 1.75, drill 0.75, body extends +Y, 3D = official S3B step |
| `MD_CONN:AMP2.0-2P_Vertical` | 3P vertical trimmed by one 2.0 mm position | pads 1/2 at (0,0)/(0,-2), 1.2 x 1.75, drill 0.75, body 4.5 x 5.9, 3D = official B2B step (rotate 270) |
| `MD_CONN:AMP2.0-2P_Horizontal` | **copy of KiCad official `JST_PH_S2B-PH-K_1x02_P2.00mm_Horizontal`** | pads 1/2 at x = 0/2, 1.2 x 1.75, drill 0.75, body extends +Y, 3D = official S2B step |
| `MD_BATT:CONN-TH_A2007WR-2P` | A2007WR 3P trimmed by one position (pads follow JST PH S2B) | pads 1/2 at (0,0)/(-2,0), 1.3 x 1.75, drill 0.75, 3D = S2B step (rotate 180, no offset) |
| `MD_HUB:CAP-TH_BD8.0-P3.50-D0.5-FD` | 8 mm radial electrolytic | pitch 3.5, drill 1.0, F.Fab circle 8 mm added |
| `MD_BATT:Fuse_2410_6125Metric` | 2410/6125 land pattern | pads 2.4 x 2.6 at 4.6 pitch (was 1.8 x 1.6, too small for 10 A) |
| `MD_CONN:MH_M2_2p3_NPTH` | 集成主控.DXF | Ø2.3 NPTH |
| `MD_CONN:MH_M2_Slot_3p6x2p2_45` | earlier DXF | 3.6 x 2.2 slot |
| `MD_CONN:SWD_Pads_1x04_P1.27mm` | 1.27 mm pitch test pads | 4 x 0.8 x 1.6 |
| `MD_HUB:pad-2(thru)` | hand-drawn wire pad | 3.0 / ø1.8, 4.0 pitch |
| `MD_HUB:pad` | M2.1 clearance | NPTH, size = drill = 2.1 |
| **`MD_BATT:TS-H613_8P`** | **photo only** | 8 pads 2.5 mm pitch + 2 LED pads; **needs first-article check** |
| **`MD_BATT:Bnana2.5X12.8` / `_2`** | **reference board only** | 1 pad ø1.7 / ø1.6, Ø6.8 body; **needs first-article check** |

The last two rows are the only footprints whose dimensions come from a
photograph rather than a drawing - measure a real part before ordering boards.

## AMP2.0 (A2007) connectors

`MD_CONN:AMP2.0-3P_Vertical` and `_Horizontal` are the 2.0 mm-pitch servo
connector family used by `MD-BATT-01` (J4) and `MD-HUB-IMU-01` (J1).

| Part | Body | 3D |
|---|---|---|
| `AMP2.0-3P_Vertical` | rebuilt 2026-12-13: 3 pads 0.75 mm drill, body 4.5 x 7.9 mm (1.7 mm from the pad row to the locking side, per JST PH B3B), silk + F.Fab + courtyard | `JST_PH_B3B-PH-K_1x03_P2.00mm_Vertical.step`, `rotate 270` |
| `AMP2.0-3P_Horizontal` | rebuilt 2026-12-14 as an exact copy of KiCad official `JST_PH_S3B-PH-K_1x03_P2.00mm_Horizontal`: pads 1/2/3 at x = 0/2/4 (2.0 mm pitch), 1.2 x 1.75, drill 0.75, body 8.0 x 7.7 mm extending +Y (opening faces +Y) | `JST_PH_S3B-PH-K_1x03_P2.00mm_Horizontal.step`, no offset |

`MD_BATT:CONN-TH_A2007WR-3P` is the right-angle variant actually fitted on
`MD-HUB-IMU-01` until 2026-12-13; it maps to
`JST_PH_S3B-PH-K_1x03_P2.00mm_Horizontal.step` with `offset (2,0,0)` and
`rotate 180`.

### 2-pin variants (2026-12-14)

| Part | Geometry | 3D |
|---|---|---|
| `AMP2.0-2P_Vertical` | 3P vertical trimmed by one 2.0 mm position: pad 1 at (0,0), pad 2 at (0,-2), body 4.5 x 5.9 mm, courtyard 5.5 x 6.9 mm | `JST_PH_B2B-PH-K_1x02_P2.00mm_Vertical.step`, `rotate 270` |
| `AMP2.0-2P_Horizontal` | exact copy of KiCad official `JST_PH_S2B-PH-K_1x02_P2.00mm_Horizontal` (same recipe as the 3P): pads 1/2 at x = 0/2, body 5.9 x 7.6 mm extending +Y, courtyard 6.9 x 8.6 mm | `JST_PH_S2B-PH-K_1x02_P2.00mm_Horizontal.step`, no offset |
| `MD_BATT:CONN-TH_A2007WR-2P` | A2007WR right-angle trimmed by one position: pad 1 at (0,0), pad 2 at (-2,0), 1.3 x 1.75 oval, 0.75 mm drill, body 5.96 x 8.8 mm | `JST_PH_S2B-PH-K_1x02_P2.00mm_Horizontal.step`, `rotate 180` |

All three use **1 = +BATT, 2 = GND** (the 3P parts are 1 = NC, 2 = +BATT,
3 = GND - a 2P harness just drops the unused first position).
`Symbols/MD_CONN.kicad_sym` carries matching 2-pin symbols whose `Footprint`
field is already filled in, so `Add Symbol` -> search `AMP2` / `A2007` finds them.

> Note: a footprint's 3D model does **not** appear when the part is marked DNP
> (do not populate) - KiCad skips DNP parts in the 3D viewer and in
> `kicad-cli pcb render`. Clear the DNP flag temporarily when checking
> mechanical clearance.

### 2-pin JST EH (2.5 mm)

EH is a **2.5 mm** family, unrelated to AMP2.0 (2.0 mm). Its 2-pin land patterns
are part of KiCad's stock `Connector_JST` library - the same library the boards
already use for `JST_EH_B3B-EH-A_1x03_P2.50mm_Vertical` (HUB CN1/3/5/7) and
`JST_EH_S3B-EH_1x03_P2.50mm_Horizontal` (IMU J3). They are **not** copied into
`MD_CONN.pretty`: the local `MD_HUB:CONN-TH_B3B-EH-A-LF-SN` copy was deleted on
2026-12-13 exactly because of that duplication.

| Symbol (`MD_CONN:`) | Value | Footprint | Pads |
|---|---|---|---|
| `EH2.5-2P_Horizontal` | `S2B-EH` | `Connector_JST:JST_EH_S2B-EH_1x02_P2.50mm_Horizontal` | 1.7 x 2.0 oval, drill 1.0, pitch 2.5, 3D = official S2B step |
| `EH2.5-2P_Vertical` | `B2B-EH-A` | `Connector_JST:JST_EH_B2B-EH-A_1x02_P2.50mm_Vertical` | 1.7 x 2.0 oval, drill 1.0, pitch 2.5, 3D = official B2B step |

Search `S2B`, `B2B` or `EH` in `Add Symbol` to find them. Pin order follows the
housing; the EH 3-pin bus convention here is 1=GND / 2=+BATT / 3=DATA, so a 2P
EH power tap is normally 1=GND / 2=+BATT (MD-BATT J4 output is the opposite:
1=+BATT / 2=GND).

`Footprints/Lib_Pollen.pretty` carries the upstream Pollen library (110 parts);
only the three logo footprints are used by `MD-HAT-01`, the rest is kept for
reuse. `LCSC_parts/easyeda2kicad.pretty` has 42 parts, 3 in use.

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
