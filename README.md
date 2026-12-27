# KiCAD libraries

Shared symbol / footprint / 3D library for **every** board in `microduck-3Board`.
A part is defined once, here; project folders no longer carry their own copy.

## Layout

The library is organised **by component type**, not by project. Project-name
libraries (`MD_BATT`, `MD_CONN`, `MD_HUB`, `MD_IMU`, `CvmCalibrator`,
`Calib_I_ref`, `Lib_Pollen`, ...) no longer exist; their parts were merged into
the type libraries below.

| Path | Contents |
|---|---|
| `Symbols/MD_Connector.kicad_sym` | connectors, headers, JST PH/EH, AMP2.0, SWD, pogo pins, battery contacts |
| `Symbols/MD_Passive.kicad_sym` | resistors, capacitors (`cape`, `Cap`, ...), inductors, filters, trimmer, bridge |
| `Symbols/MD_Semiconductor.kicad_sym` | diodes, LEDs, TVS/ESD, transistors, MOSFETs |
| `Symbols/MD_IC.kicad_sym` | MCUs, logic, memory, interface, audio, motor drivers, ADCs |
| `Symbols/MD_Power.kicad_sym` | LDOs, DC/DC, battery chargers/BMS, references, power ports (`TLV70433DBVR_SOT23-5`) |
| `Symbols/MD_Sensor.kicad_sym` | IMUs, magnetic encoders/hall sensors, current/temperature sensors, microphone (`LSM6DSV16X`) |
| `Symbols/MD_Switch.kicad_sym` | push/slide/tactile switches |
| `Symbols/MD_Relay.kicad_sym` | relays, contactors, solid-state relays |
| `Symbols/MD_Battery.kicad_sym` | battery holders and battery contacts (`Bnana_Pin`) |
| `Symbols/MD_Fuse.kicad_sym` | fuse holders |
| `Symbols/MD_Module.kicad_sym` | CM4, TMC module, board/module symbols |
| `Symbols/MD_Mechanical.kicad_sym` | solder pads (`pad`, `pad-2`) |
| `Symbols/MD_Graphic.kicad_sym` | logos / board graphics |
| `Footprints/MD_Connector.pretty` | connectors, headers, USB, JST, Molex, TE, XT, pogo, SWD, edge/FFC/FPC |
| `Footprints/MD_Capacitor.pretty` | electrolytic and SMD capacitor footprints |
| `Footprints/MD_Resistor.pretty` | chip/power resistors, trimmers |
| `Footprints/MD_Inductor.pretty` | inductor footprints |
| `Footprints/MD_Passive.pretty` | generic chip passives, EMI filters |
| `Footprints/MD_Diode.pretty` | diodes, LEDs, TVS/SMB/SMC/SOD packages |
| `Footprints/MD_IC.pretty` | QFN/QFP/SOIC/SOP/SOT/DFN/MSOP/TO-252 and similar packages |
| `Footprints/MD_Sensor.pretty` | dedicated sensor packages (`BMI088`, MEMS microphone) |
| `Footprints/MD_Switch.pretty` | push/slide/tactile switches |
| `Footprints/MD_Relay.pretty` | relays/contactors/SSR |
| `Footprints/MD_Battery.pretty` | battery holders and battery contacts |
| `Footprints/MD_Fuse.pretty` | fuse and fuse-holder footprints |
| `Footprints/MD_Timing.pretty` | oscillators / crystals |
| `Footprints/MD_Module.pretty` | CM4, Arduino shield, modules, DC/DC converter modules |
| `Footprints/MD_RF.pretty` | NFC antennas |
| `Footprints/MD_Mechanical.pretty` | mounting holes, spacers, test points, solder pads, solderable pads |
| `Footprints/MD_Graphic.pretty` | logos / graphic footprints |
| `3d_models/` | flat STEP/STP models by part/vendor name; `3d_models/LCSC_parts/` holds imported EasyEDA 3D shapes |
| `legacy/Altium/` | original Altium `.PcbLib` source files (not KiCad libraries) |
| `Docs/`, `Templates/` | images, drawing sheet template |

## How the projects use it

Each project defines two **project variables** in its `.kicad_pro`
(`Project -> Project Variables`):

```
KICAD_USER_LIB   = ${KIPRJMOD}/../lib_KiCAD
KICAD_USER_3DMOD = ${KIPRJMOD}/../lib_KiCAD/3d_models
```

All project `fp-lib-table` / `sym-lib-table` files list the type libraries above
using those variables, for example:

```
(fp_lib_table
  (version 7)
  (lib (name "MD_Connector")(type "KiCad")(uri "${KICAD_USER_LIB}/Footprints/MD_Connector.pretty")(options "")(descr "Microduck shared MD_Connector footprints"))
  (lib (name "MD_IC")(type "KiCad")(uri "${KICAD_USER_LIB}/Footprints/MD_IC.pretty")(options "")(descr "Microduck shared MD_IC footprints"))
  ... one entry per type library ...
)

(sym_lib_table
  (version 7)
  (lib (name "MD_Connector")(type "KiCad")(uri "${KICAD_USER_LIB}/Symbols/MD_Connector.kicad_sym")(options "")(descr "Microduck shared MD_Connector symbols"))
  (lib (name "MD_IC")(type "KiCad")(uri "${KICAD_USER_LIB}/Symbols/MD_IC.kicad_sym")(options "")(descr "Microduck shared MD_IC symbols"))
  ... one entry per type library ...
)
```

3D model references in footprints use `${KICAD_USER_3DMOD}/<model>.step` or
`${KICAD_USER_3DMOD}/LCSC_parts/<model>.step`. The project variables must exist
when a board is opened - the project-level definition is enough, nothing has to be
set in KiCad's global preferences.

To use this library from a project **outside** this repository, also add
`KICAD_USER_LIB` and `KICAD_USER_3DMOD` in *Preferences -> Configure Paths*
(or `KICAD_USER_LIBRARIES_DIR` as shown in `Docs/img/user_paths.png`).

## Conventions

- **Type first, not project.** Put a part into the matching type library
  (`MD_Connector`, `MD_Passive`, `MD_IC`, `MD_Resistor`, ...); never create
  project-named libraries such as `MD_BATT` / `MD_HUB` / `CvmCalibrator`.
- **One copy per part.** Never copy a `.pretty` / `.kicad_sym` / `.step` into a
  project folder - add it here and reference it.
- 3D models: flat `${KICAD_USER_3DMOD}/<part>.step`; imported LCSC/EasyEDA
  shapes go under `3d_models/LCSC_parts/`.
- Footprints and symbols must be in current (KiCad 8+) format; legacy source
  files that cannot be converted live under `legacy/`.

## Removed 2026-12-13 (dead / bogus parts)

Cleaned after auditing every footprint against `Spec/ePH.pdf` / `Spec/eEH.pdf`
and against the 3D files that actually exist:

| Removed | Why |
|---|---|
| `MD_HUB:CONN-TH_B3B-EH-A-LF-SN` | superseded by `Connector_JST:JST_EH_B3B-EH-A_1x03_P2.50mm_Vertical`; 0 boards referenced it; its 3D model never existed |
| `MD_HUB:CONN-TH_B3B-PH-K-S` | same, replaced by `Connector_JST:JST_PH_B3B-PH-K_1x03_P2.00mm_Vertical` |
| `MD_CONN:MH_M2_Slot_8x3_45` | superseded by `MH_M2_2p3_NPTH`, unused |
| `MD_CONN:MH_M2_2.2_NPTH` | superseded by `MH_M2_2p3_NPTH`, unused |

17 dangling `(model ...)` blocks were also stripped (all in the legacy Pollen library (now merged into type libraries)
plus `MD_Connector:HAT_J4_2x20_SMD_no_NPTH`): they pointed at `.wrl`/`.step` files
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
- `MD_Capacitor:CAP-TH_BD8.0-P3.50-D0.5-FD` - points at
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
| `MD_Connector:CONN-TH_A2007WR-3P` | JST PH B3B/S3B (Spec/ePH.pdf) | pad 1.3 x 1.75, drill **0.75** (was 1.0, out of spec), pitch 2.0 |
| `MD_Connector:AMP2.0-3P_Vertical` | JST PH B3B-PH-K-S envelope | body 4.5 x 7.9, drill 0.75, 3D = official B3B step (rotate 270) |
| `MD_Connector:AMP2.0-3P_Horizontal` | **copy of KiCad official `JST_PH_S3B-PH-K_1x03_P2.00mm_Horizontal`** (2026-12-14) | pads 1/2/3 at x = 0/2/4, 1.2 x 1.75, drill 0.75, body extends +Y, 3D = official S3B step |
| `MD_Connector:AMP2.0-2P_Vertical` | 3P vertical trimmed by one 2.0 mm position | pads 1/2 at (0,0)/(0,-2), 1.2 x 1.75, drill 0.75, body 4.5 x 5.9, 3D = official B2B step (rotate 270) |
| `MD_Connector:AMP2.0-2P_Horizontal` | **copy of KiCad official `JST_PH_S2B-PH-K_1x02_P2.00mm_Horizontal`** | pads 1/2 at x = 0/2, 1.2 x 1.75, drill 0.75, body extends +Y, 3D = official S2B step |
| `MD_Connector:CONN-TH_A2007WR-2P` | A2007WR 3P trimmed by one position (pads follow JST PH S2B) | pads 1/2 at (0,0)/(-2,0), 1.3 x 1.75, drill 0.75, 3D = S2B step (rotate 180, no offset) |
| `MD_Capacitor:CAP-TH_BD8.0-P3.50-D0.5-FD` | 8 mm radial electrolytic | pitch 3.5, drill 1.0, F.Fab circle 8 mm added |
| `MD_Fuse:Fuse_2410_6125Metric` | 2410/6125 land pattern | pads 2.4 x 2.6 at 4.6 pitch (was 1.8 x 1.6, too small for 10 A) |
| `MD_Mechanical:MH_M2_2p3_NPTH` | 集成主控.DXF | Ø2.3 NPTH |
| `MD_Mechanical:MH_M2_Slot_3p6x2p2_45` | earlier DXF | 3.6 x 2.2 slot |
| `MD_Connector:SWD_Pads_1x04_P1.27mm` | 1.27 mm pitch test pads | 4 x 0.8 x 1.6 |
| `MD_Mechanical:pad-2(thru)` | hand-drawn wire pad | 3.0 / ø1.8, 4.0 pitch |
| `MD_Mechanical:pad` | M2.1 clearance | NPTH, size = drill = 2.1 |
| **`MD_Switch:TS-H613_8P`** | **photo only** | 8 pads 2.5 mm pitch + 2 LED pads; **needs first-article check** |
| **`MD_Battery:Bnana2.5X12.8` / `_2`** | **reference board only** | 1 pad ø1.7 / ø1.6, Ø6.8 body; **needs first-article check** |

The last two rows are the only footprints whose dimensions come from a
photograph rather than a drawing - measure a real part before ordering boards.

## AMP2.0 (A2007) connectors

`MD_Connector:AMP2.0-3P_Vertical` and `_Horizontal` are the 2.0 mm-pitch servo
connector family used by `MD-BATT-01` (J4) and `MD-HUB-IMU-01` (J1).

| Part | Body | 3D |
|---|---|---|
| `AMP2.0-3P_Vertical` | rebuilt 2026-12-13: 3 pads 0.75 mm drill, body 4.5 x 7.9 mm (1.7 mm from the pad row to the locking side, per JST PH B3B), silk + F.Fab + courtyard | `JST_PH_B3B-PH-K_1x03_P2.00mm_Vertical.step`, `rotate 270` |
| `AMP2.0-3P_Horizontal` | rebuilt 2026-12-14 as an exact copy of KiCad official `JST_PH_S3B-PH-K_1x03_P2.00mm_Horizontal`: pads 1/2/3 at x = 0/2/4 (2.0 mm pitch), 1.2 x 1.75, drill 0.75, body 8.0 x 7.7 mm extending +Y (opening faces +Y) | `JST_PH_S3B-PH-K_1x03_P2.00mm_Horizontal.step`, no offset |

`MD_Connector:CONN-TH_A2007WR-3P` is the right-angle variant actually fitted on
`MD-HUB-IMU-01` until 2026-12-13; it maps to
`JST_PH_S3B-PH-K_1x03_P2.00mm_Horizontal.step` with `offset (2,0,0)` and
`rotate 180`.

### 2-pin variants (2026-12-14)

| Part | Geometry | 3D |
|---|---|---|
| `AMP2.0-2P_Vertical` | 3P vertical trimmed by one 2.0 mm position: pad 1 at (0,0), pad 2 at (0,-2), body 4.5 x 5.9 mm, courtyard 5.5 x 6.9 mm | `JST_PH_B2B-PH-K_1x02_P2.00mm_Vertical.step`, `rotate 270` |
| `AMP2.0-2P_Horizontal` | exact copy of KiCad official `JST_PH_S2B-PH-K_1x02_P2.00mm_Horizontal` (same recipe as the 3P): pads 1/2 at x = 0/2, body 5.9 x 7.6 mm extending +Y, courtyard 6.9 x 8.6 mm | `JST_PH_S2B-PH-K_1x02_P2.00mm_Horizontal.step`, no offset |
| `MD_Connector:CONN-TH_A2007WR-2P` | A2007WR right-angle trimmed by one position: pad 1 at (0,0), pad 2 at (-2,0), 1.3 x 1.75 oval, 0.75 mm drill, body 5.96 x 8.8 mm | `JST_PH_S2B-PH-K_1x02_P2.00mm_Horizontal.step`, `rotate 180` |

All three use **1 = +BATT, 2 = GND** (the 3P parts are 1 = NC, 2 = +BATT,
3 = GND - a 2P harness just drops the unused first position).
`Symbols/MD_Connector.kicad_sym` carries matching 2-pin symbols whose `Footprint`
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
`MD_Connector.pretty / MD_Mechanical.pretty`: the local `MD_HUB:CONN-TH_B3B-EH-A-LF-SN` copy was deleted on
2026-12-13 exactly because of that duplication.

| Symbol (`MD_Connector:`) | Value | Footprint | Pads |
|---|---|---|---|
| `EH2.5-2P_Horizontal` | `S2B-EH` | `Connector_JST:JST_EH_S2B-EH_1x02_P2.50mm_Horizontal` | 1.7 x 2.0 oval, drill 1.0, pitch 2.5, 3D = official S2B step |
| `EH2.5-2P_Vertical` | `B2B-EH-A` | `Connector_JST:JST_EH_B2B-EH-A_1x02_P2.50mm_Vertical` | 1.7 x 2.0 oval, drill 1.0, pitch 2.5, 3D = official B2B step |

Search `S2B`, `B2B` or `EH` in `Add Symbol` to find them. Pin order follows the
housing; the EH 3-pin bus convention here is 1=GND / 2=+BATT / 3=DATA, so a 2P
EH power tap is normally 1=GND / 2=+BATT (MD-BATT J4 output is the opposite:
1=+BATT / 2=GND).

All legacy Pollen, EasyEDA/LCSC and CvmCalibrator footprints have been merged
into the type libraries above; LCSC/EasyEDA 3D shapes live in
`3d_models/LCSC_parts/`.

## Other known gaps

- `MD_Semiconductor:AO4435` keeps its original default footprint field
  `Chromapi_FP:ao4435_SOIC127P600X175-8N` (legacy); that footprint library was never part of
  this repo (the part is not placed on `MD-HAT-01`).
- the two old duplicates (`Vendor:HY2120` and `Library_Pollen:HY2120`) have
  been merged into one canonical symbol `MD_Power:HY2120` in `MD_Power.kicad_sym`.

## Upstream

Fork of [cerik/lib_KiCAD](https://github.com/cerik/lib_KiCAD) (Pollen Robotics).
