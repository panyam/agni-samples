# Provenance

One section per design: who published it, under what terms, and what was changed.

Read the modification line first.  Some agni tests compare a read of a design against the output of
the tool that produced it, and an edited file can't serve as that reference.  So the expected
answer is "none".

## jetson-agx-thor-baseboard

| | |
|---|---|
| Upstream | Antmicro, baseboard for NVIDIA Jetson AGX Thor |
| Source | shipped in the KiCad 9 `demos/` directory; upstream project by [Antmicro](https://antmicro.com) |
| Licence | Apache-2.0 (`boards/jetson-agx-thor-baseboard/LICENSE`) |
| Copyright | (c) 2025-2026 Antmicro |
| Taken | 2026-09-07, from a KiCad 9 installation |
| Modifications | **None.**  Design files are byte-identical to upstream. |
| Not included | the `img/` renders from the upstream repo |
| Added | `design.yaml`, agni's descriptor (Apache-2.0): the entry, the board as a companion, and which connectors are internal to the product |

17 sheets, 1123 components, 1387 nets as KiCad resolves them.  Carries I2C, MDIO, PCIe, USB, CSI and
DisplayPort, and an `MPN` property on every footprint.

## royalblue54L-feather

| | |
|---|---|
| Upstream | RoyalBlue54L Feather, an ARM + RISC-V Feather board (nRF54L15) |
| Source | shipped in the KiCad 9 `demos/` directory |
| Licence | CERN-OHL-P v2, permissive (`boards/royalblue54L-feather/LICENSE`) |
| Taken | 2026-09-07, from a KiCad 9 installation |
| Modifications | **None** to any design file. |
| Not included | `img/` renders, `.kicad_prl` and `.lck` editor state |
| Added | `design.yaml` beside the Feather and beside the NFC antenna, agni's descriptors (Apache-2.0). The Feather's declares no board, because its `.kicad_pcb` does not parse (agni issue 681) |

71 components on one sheet, with its symbol libraries in `lib/` and a `sym-lib-table`.

## hackrf-one

| | |
|---|---|
| Upstream | HackRF One, a wideband software-defined radio, by Great Scott Gadgets |
| Source | [greatscottgadgets/hackrf](https://github.com/greatscottgadgets/hackrf), `hardware/hackrf-one/`, commit `468c5d93` |
| Licence | CERN-OHL-P v2, permissive (`boards/hackrf-one/LICENSE`, the hardware folder's own; the repo's GPL covers the firmware) |
| Copyright | (c) 2012-2022 Great Scott Gadgets |
| Taken | 2026-10-30 |
| Modifications | **None** to any design file. |
| Not included | `acrylic_case/` and `PlasticCase_CAD/` enclosure drawings, `.kicad_prl` editor state |
| Added | `design.yaml`, agni's descriptor (Apache-2.0) |

KiCad 6 format (schematic `20211123`, board `20211014`). 4 sheets, 418 components, 379 nets as KiCad
10 resolves them.

## glasgow-revC3

| | |
|---|---|
| Upstream | Glasgow Interface Explorer, revision C3 (the revision that shipped) |
| Source | [GlasgowEmbedded/glasgow](https://github.com/GlasgowEmbedded/glasgow), `hardware/boards/glasgow/revC3/`, commit `d0fbcf28` |
| Licence | 0BSD (`boards/glasgow-revC3/LICENSE`, copied from the repo root's `LICENSE-0BSD.txt`) |
| Copyright | (c) Glasgow Interface Explorer contributors |
| Taken | 2026-10-30 |
| Modifications | **None** to any design file. |
| Not included | `output/` fabrication outputs and renders, `.kicad_prl`. The shared `hardware/symbols` and `hardware/footprints` libraries the lib tables name at `../../` are not included; the schematic embeds every symbol it places and the board every footprint |
| Added | `design.yaml`, agni's descriptor (Apache-2.0); `README.md` is the repo root's; `params/tpd3s014.textproto` (Apache-2.0), facts transcribed by hand from TI's TPD3S0x4 datasheet SLVSCP4B (revised August 2015), each citing its page; an `io_map` in `design.yaml`, the FX2's pin assignments as Glasgow's firmware makes them (`firmware/fx2/glasgow_gpio.h` at the same commit) |

KiCad 7 format (`20230121`). 3 sheets, 257 components, 251 nets as KiCad 10 resolves them.

## cynthion

| | |
|---|---|
| Upstream | Cynthion, a USB test instrument, by Great Scott Gadgets |
| Source | [greatscottgadgets/cynthion-hardware](https://github.com/greatscottgadgets/cynthion-hardware), repo root, commit `13aa71c2` |
| Licence | CERN-OHL-P v2, permissive (`boards/cynthion/LICENSE`) |
| Copyright | (c) 2019-2024 Great Scott Gadgets |
| Taken | 2026-10-30 |
| Modifications | **None** to any design file. |
| Not included | `.kicad_prl`, the repo's `.gitignore` |
| Added | `design.yaml`, agni's descriptor (Apache-2.0) |

KiCad 7 format (`20230121`). 17 sheets, 348 components, 375 nets as KiCad 10 resolves them.

## mnt-reform-motherboard30

| | |
|---|---|
| Upstream | MNT Reform 2 motherboard, version 3.0, by MNT Research |
| Source | [source.mnt.re/reform/reform](https://source.mnt.re/reform/reform), `reform2-motherboard30-pcb/`, commit `9dcb9a8d` |
| Licence | CERN-OHL-S v2, strongly reciprocal (`boards/mnt-reform-motherboard30/LICENSE`, copied from the repo's `LICENSES/`) |
| Copyright | (c) 2018-2020 MNT Research GmbH |
| Taken | 2026-10-30 |
| Modifications | **None** to any design file. |
| Not included | `3d-models/` (95MB of STEP files), `graphics/` silkscreen artwork, `.kicad_prl` |
| Added | `design.yaml`, agni's descriptor (Apache-2.0); `README.md` is the repo root's, which states the licences and the MNT trademark terms |

KiCad 8 format (`20231120`). 13 sheets, 529 components, 681 nets as KiCad 10 resolves them. The
"MNT" and "MNT Reform" marks are MNT Research's trademarks, and CERN-OHL-S doesn't license them. The
trademark terms permit redistributing the files unmodified, and this repo does only that.

## rp-micro

| | |
|---|---|
| Upstream | RP Micro, a Pro Micro-sized RP2040 board, by siderakb |
| Source | [siderakb/rp-micro](https://github.com/siderakb/rp-micro), `hardware/`, `PCBA/rp-micro_bom.csv`, `LICENSE` and `README.md`, commit `a7baf360`. `hardware/` and `PCBA/` are flattened into the board's folder, as every board here keeps its KiCad project at its root |
| Licence | CERN-OHL-P v2, permissive (`boards/rp-micro/LICENSE`) |
| Taken | 2026-12-13 |
| Modifications | **None** to any file's bytes.  Each git blob hash matches upstream's at that commit. |
| Not included | `bom/ibom.html`, `PCBA/rp-micro_cpl.csv`, `.kicad_prl`, the FreeCAD and STEP models under `hardware/rp-micro.pretty/3d-models/`, `.github/`, `changelog.md` |
| Added | `design.yaml`, agni's descriptor (Apache-2.0). It reads the upstream BOM, whose `Comment` column carries each part's number, so U1 joins as `RP2040` |

KiCad 6 format (`20211123`). One sheet, 42 components, 62 nets as agni reads them. The RP2040's
datasheet is fetched, never shipped ("Datasheets fetched from their publishers"). The upstream BOM
orders C7 and C13, which the schematic does not place, and agni's `bom-line-not-on-board` reports
both.

## ODB++ jobs (`odb/`)

### foxBMS boards, written by Altium Designer (`odb/altium/foxbms/`)

| | |
|---|---|
| Upstream | foxBMS 1, the battery management system by Fraunhofer IISB |
| Source | https://github.com/foxBMS/foxbms-1, `hardware/<board>/<board>.zip` at commit `e6c9a20e6fbc`, the member `Fabrication/odb++/<name>.zip` |
| Licence | CC-BY-4.0 (`odb/altium/foxbms/LICENSE`), the licence foxBMS states for its hardware and documentation |
| Attribution | This product uses parts of foxBMS® (the phrase foxBMS asks for). |
| Taken | 2026-10-30 |
| Modifications | **None.**  Each `<board>.odb.zip` is the published ODB++ archive, byte-identical, renamed for the board it belongs to. |
| Not included | the Altium sources, schematics PDFs, BOMs and Gerbers in the same packages |

Five boards: extension, interface, master, and the two slaves. They have 74 to 591 parts and 11 to 14
layers. They were the engine's first ODB++ jobs from a tool other than KiCad. agni's gate reads them
for parts of the format that KiCad's exporter never writes, such as feature groups, through-hole
pads and silkscreen text records, and for a job with no `misc/info`.

### foxBMS boards as Altium saved them (`altium/foxbms/`)

| | |
|---|---|
| Upstream | foxBMS 1, the battery management system by Fraunhofer IISB |
| Source | https://github.com/foxBMS/foxbms-1, `hardware/<board>/<board>.zip` at commit `e6c9a20e6fbc`, the member `Sources/<name>.PcbDoc` |
| Licence | CC-BY-4.0 (`altium/foxbms/LICENSE`), the licence foxBMS states for its hardware and documentation |
| Attribution | This product uses parts of foxBMS® (the phrase foxBMS asks for). |
| Taken | 2026-11-05 |
| Modifications | **None.**  Each `.PcbDoc` is byte-identical to the member of its board's package. |
| Not included | the schematics (`.SchDoc`), the project and variant files, PDFs and assembly files |

The same five boards as `odb/altium/foxbms/`, as binary Altium board files. Each board's package
holds its `.PcbDoc` and its ODB++ job side by side, and the job is byte-identical to the one in
`odb-altium`. So agni's `.PcbDoc` reader is held to Altium's own export of the same board
(panyam/agni#1349).

### OpenSpeechPlatform boards, ASCII and binary (`altium/osp-carrier-v8/`, `altium/osp-djb-v2-rigid/`)

| | |
|---|---|
| Upstream | the Open Speech Platform carrier (V8) and DJB v2 rigid boards, by UC San Diego |
| Source | [nihospr01/OpenSpeechPlatform-2020B](https://github.com/nihospr01/OpenSpeechPlatform-2020B), `Hardware/Carrier (PCD)/OSP_Carrier_V8/` and `Hardware/DJB (Digital BTE-RIC)/djb_v2/djb_v2_rigid/`, commit `592fd4da` |
| Licence | BSD-2-Clause (each folder's `LICENSE`, the repo's own) |
| Copyright | (c) 2018 Regents of the University of California |
| Taken | 2026-11-08 |
| Files | each board's binary `.PcbDoc`, the ASCII `.PcbDoc` Altium saved of it under `Outputs/Assembly/`, and the Gerbers, drill and reports in `Outputs/Fabrication/` |
| Modifications | **None.** Every file is byte-identical to upstream, checked against its git blob hash. |
| Not included | the schematics, project files, BOM and placement spreadsheets, and PDFs |

Altium saves a `.PcbDoc` in either form. The binary one is a compound file, and the ASCII one holds
one `|RECORD=...|` property list per line. Each pair is one board, so agni's ASCII read can be held to
its binary read (panyam/agni#1393). The carrier holds 182 components and 144 nets, and the DJB 72
and 47.

### KiCad boards, exported by kicad-cli (`odb/kicad/`)

| | |
|---|---|
| Upstream | the boards under `boards/`, each under its own licence above |
| Made with | `kicad-cli pcb export odb --compression none --precision 6`, KiCad 10.0.6 (`make odb-kicad-jobs`) |
| Modifications | **Derived.**  Each is KiCad's export of the board beside it, with the two export timestamps fixed so a regeneration is stable.  Its licence is the board's. |

agni reads each board twice, from its `.kicad_pcb` and from its export, and requires the two reads to
agree. So the board each export came from also serves as its oracle.

### Allegro jobs (`odb/allegro/`)

These ODB++ jobs came out of Cadence Allegro. Each is byte-identical to the file its publisher
released. Each was checked against git's blob hash, and the Git LFS one against its pointer's sha256.
Each job's `misc/info` names an Allegro extract as its source. The `SAVE_APP` line names the tool
that wrote the job file itself, and it differs across the three. One was Allegro's own ODB++ writer,
and the other two were Valor tools that turn an Allegro extract into a job. Each file is renamed to
`<name>.odb.tgz`, following the convention in `odb/`.

### pc069 rev c, written by Allegro (`odb/allegro/pc069/`)

| | |
|---|---|
| Upstream | DUNE Timing System reference hardware FMC (pc069), University of Bristol HEP |
| Source | [uob-hep-cad/uob-hep-pc069](https://github.com/uob-hep-cad/uob-hep-pc069), `hardware/Manufacturing/artwork/pc069c_25-manufacturing-artwork-2025-02-06/pc069c_toplevel_25.tgz`, commit `d86f9c06` |
| Licence | CERN-OHL-S-2.0 (`odb/allegro/pc069/LICENSE`, the repo's own) |
| Taken | 2026-11-05 |
| Modifications | **None.**  Renamed to `pc069c_toplevel_25.odb.tgz`. |
| Not included | the `.brd`, the `pst*.dat` packager netlist, the PDFs, and the older pc069b_16 and pc069c_23 jobs |

`SAVE_APP=ODB++ Cadence Allegro 2409.0000`, written 2025-02-06, ODB++ 8. agni reads 197 components,
123 nets and 19 layers.

### OpenCellular breakout board (`odb/allegro/opencellular-breakout/`)

| | |
|---|---|
| Upstream | OpenCellular Connect-1 breakout board, Telecom Infra Project |
| Source | [Telecominfraproject/OpenCellular](https://github.com/Telecominfraproject/OpenCellular), `electronics/breakout/odb++/odbjob.tgz`, commit `0d5d7b00` |
| Licence | CC-BY-4.0 (`odb/allegro/opencellular-breakout/LICENSE`, the repo's `LICENSE-HARDWARE`) |
| Taken | 2026-11-05 |
| Modifications | **None.**  Renamed to `opencellular-breakout.odb.tgz`. |
| Not included | the `.brd`, the OrCAD `.DSN`, and the repo's other ten ODB++ jobs. Two of those came from Xpedition and PADS rather than Allegro |

`SAVE_APP=ODB++ Viewer 9.6`, written 2017-01-05, ODB++ 8. agni reads 68 components, 75 nets and 15
layers.

### Zaius LOM/VGA card (`odb/allegro/zaius-lv-card/`)

| | |
|---|---|
| Upstream | Zaius / Barreleye G2 LOM and VGA card (EVT), contributed to the Open Compute Project |
| Source | [opencomputeproject/zaius-barreleye-g2](https://github.com/opencomputeproject/zaius-barreleye-g2), `HW/EE/GBR/EVT/LOM_VGA Card/Zaius-EVT-LAYOUT-LV_Card-ODB-X00-20160824-Final.zip` (Git LFS), commit `125c5c26` |
| Licence | OCP Hardware License-Permissive 1.0 (`odb/allegro/zaius-lv-card/LICENSE`, the repo's `license.md`) |
| Taken | 2026-11-05 |
| Modifications | **None** to the job.  The upstream zip is a release package holding the job as `Zaius-EVT-LV_Card-X00_V6.tgz` beside two PDFs. That inner file is kept with its bytes unchanged, renamed to `zaius-lv-card.odb.tgz` (sha256 `d91d00a1`). |
| Not included | the package's two PDFs (the PCBA drawing and the stackup report), and the repo's four other jobs, 6 to 64MB each |

`SAVE_APP=Valor NPI 9.2.0 Update 1`, written 2016-08-24, ODB++ 6. agni reads 34 components, 39 nets
and 12 layers.

## Allegro boards (`allegro/`)

### BeagleBone AI (`allegro/beaglebone-ai/`)

| | |
|---|---|
| Upstream | BeagleBone AI, by BeagleBoard.org |
| Source | [beagleboard/beaglebone-ai](https://github.com/beagleboard/beaglebone-ai), `HW/BeagleBone-AI.brd`, `HW/cds2f_BeagleBone-AI.txt`, and the twelve copper films and `photoplot.log` in `MFG/`, commit `819b6268` |
| Licence | CC-BY-4.0 (`allegro/beaglebone-ai/LICENSE`, the repo's own) |
| Copyright | (c) 2019 Jason Kridner, Texas Instruments; (c) 2019 Embest Technology Co., Ltd.; (c) 2020 Seeed Technology Co., Ltd |
| Taken | 2026-11-05 |
| Modifications | **None.**  Every file is byte-identical to upstream. |
| Not included | the OrCAD schematic (`.dsn`), the RevA2 board, the mask, paste, silk, assembly and drill films, BOMs and PDFs |

An Allegro 17.2 board, with 716 components and 12 copper layers. Allegro wrote
`cds2f_BeagleBone-AI.txt` from this board, as the extract's `J!` header row records. It lists each
component's placement, and each pin's net, name and position. It also lists the vias with their nets,
and the padstacks on each layer. agni's Allegro reader is held to it.

`MFG/` holds the copper films Allegro 17.2-S049 plotted from this board, one per layer, as
`photoplot.log` records. agni holds each copper layer it reads to its film (panyam/agni#1376).

### The other Allegro boards

No publisher released an extract for these three. So they ship in `allegro-boards` with the other
files Allegro wrote beside each board, and a `.brd` read can be checked against those. The Gerbers
and drill files check copper and holes, and a placement report checks part positions.

Each `.brd` opens with a 4-byte header word. BeagleBoard's Allegro boards use three of them, and
these three boards have one each. The AI-64 shares `00 04 14 00` with the BeagleBone AI, and the
section above records the BeagleBone AI as Allegro 17.2. BeaglePlay has `02 09 14 00`, and so do
BeagleV-Ahead and PocketBeagle 2. BeagleV-Fire has `02 15 14 00`, and so does BeagleY-AI. The `.brd`
files carry no readable version string. The Gerbers name their writer, Allegro 17.4-S032 for
BeaglePlay and 17.4-S031 for BeagleV-Fire, so both later headers come from 17.4 builds.

Files keep their upstream paths under each board's folder. Allegro's numbered backups
(`art_param.txt,1`, `nc_param.txt,1`) are left out as editor state.

### BeaglePlay (`allegro/beagleplay/`)

| | |
|---|---|
| Upstream | BeaglePlay, by BeagleBoard.org |
| Source | [beagleboard/beagleplay](https://github.com/beagleboard/beagleplay), commit `7a59a98a` |
| Licence | CC-BY-4.0 (`allegro/beagleplay/LICENSE`, the repo's own) |
| Copyright | (c) 2023 Seeed Technology Co., Ltd; (c) 2023 BeagleBoard.org Foundation |
| Taken | 2026-11-05 |
| Files | `Design/20230215_beagleplayv022_10.brd`, the OrCAD schematic `Design/BEAGLEPLAYV10_221227.DSN`, the Gerbers, drill and route files in `MFG/gerber_beagleplayv022_230215/`, and `BeaglePlay_bom.csv` |
| Modifications | **None.**  Every file is byte-identical to upstream, checked against its git blob hash. |
| Not included | PDFs, the placement spreadsheet, certification reports, and the two `,1` backups |
| Added | `design.yaml`, agni's descriptor (Apache-2.0). It names the Capture schematic as the entry, and leaves the board out until agni reads its Allegro release (agni issue 1355) |

`.brd` header `02 09 14 00`. 8 copper layers (`L1_top` to `L8_bottom`). The Gerbers record
"Cadence Allegro 17.4-S032", written 2023-02-15.

### BeagleV-Fire (`allegro/beaglev-fire/`)

| | |
|---|---|
| Upstream | BeagleV-Fire, by BeagleBoard.org |
| Source | [beagleboard/beaglev-fire](https://github.com/beagleboard/beaglev-fire), commit `cdbd4b68` |
| Licence | CC-BY-4.0 (`allegro/beaglev-fire/LICENSE`, the repo's own) |
| Copyright | (c) 2023 Seeed Technology Co., Ltd; (c) 2023 BeagleBoard.org Foundation |
| Taken | 2026-11-05 |
| Files | `design/BeagleV-FIRE_REV-A_230911.brd`, the OrCAD schematic `design/BeagleV-FIRE_REV-A_230911.DSN`, the Gerbers, drill and route files in `design/gerbers/`, and `design/BeagleV-Fire_BOM.csv` |
| Modifications | **None.**  Every file is byte-identical to upstream, checked against its git blob hash. |
| Not included | PDFs, 3D models, and the two `,1` backups |
| Added | `design.yaml`, agni's descriptor (Apache-2.0). It names the Capture schematic as the entry, and leaves the board out until agni reads its Allegro release (agni issue 1355) |

`.brd` header `02 15 14 00`. 12 copper layers (`TOP`, `LAY2_GND` to `LAY11_GND`, `BOTTOM`). The Gerbers
record "Cadence Allegro 17.4-S031", written 2023-09-26.

### BeagleBone AI-64 (`allegro/beaglebone-ai-64/`)

| | |
|---|---|
| Upstream | BeagleBone AI-64, Rev B1, by BeagleBoard.org |
| Source | [beagleboard/beaglebone-ai-64](https://github.com/beagleboard/beaglebone-ai-64), commit `7313ca3c` |
| Licence | CC-BY-4.0 (`allegro/beaglebone-ai-64/LICENSE`, the repo's own) |
| Copyright | (c) 2021-2022 BeagleBoard.org Foundation; (c) 2021-2022 Seeed Technology Co., Ltd |
| Taken | 2026-11-05 |
| Files | `hw/BeagleBone_AI-64_Rev_B1_PCB_220602.brd`, the placement report `hw/BeagleBone_AI-64_Rev_B1_ASSY_XY_220602.csv`, and `hw/BeagleBone_AI-64_Rev_B1_BOM_220602.csv` |
| Modifications | **None.**  Every file is byte-identical to upstream, checked against its git blob hash. |
| Not included | the OrCAD schematic (`.DSN`, 30MB), the PDF schematic and the TI documentation |

`.brd` header `00 04 14 00`. The placement report is Allegro's Component Report: 1166 components, each
with its device, package, position, rotation and side.

### Allegro boards with their own export

The publisher of each of these boards also released an export of the same board. Those exports ship
in the `cadence-exports` tarball, and a `.brd` read can be held to its export, pin by pin and net by
net. Each file is byte-identical to upstream, checked against git's blob hash. Each board's `LICENSE`
is a copy of the one beside its export, since both come from the same repo. Their header words add
three more families to the three above.

### pc069 rev c board (`allegro/pc069/`)

| | |
|---|---|
| Source | [uob-hep-cad/uob-hep-pc069](https://github.com/uob-hep-cad/uob-hep-pc069), `hardware/Cadence/worklib/pc069c_toplevel/physical/pc069c_toplevel_25.brd`, commit `d86f9c06` |
| Licence | CERN-OHL-S-2.0 |
| Paired with | `odb/allegro/pc069/pc069c_toplevel_25.odb.tgz`, the ODB++ job of the same revision, 25 |
| Not included | revisions 19 to 24, the `EDA-02319` and `alinx_acau15_carrier` boards beside it |

`.brd` header `00 02 15 00`. Its job was written by Allegro 2409.

### OpenCellular breakout board (`allegro/opencellular-breakout/`)

| | |
|---|---|
| Source | [Telecominfraproject/OpenCellular](https://github.com/Telecominfraproject/OpenCellular), `electronics/breakout/board/OC_CONNECT-1_BREAKOUT_LIFE-3.brd`, commit `0d5d7b00` |
| Licence | CC-BY-4.0 |
| Paired with | `odb/allegro/opencellular-breakout/opencellular-breakout.odb.tgz` |

`.brd` header `04 15 13 00`.

### Boards from earlier Allegro releases

These three boards were saved by Allegro releases older than 16.6, and agni does not read them yet
(panyam/agni#1355). Each ships with other files its publisher released beside it, so a read can be
held to them once it exists. Every file is byte-identical to upstream, checked against its git blob
hash, and keeps its upstream path under the board's folder.

### SLUGS v2 autopilot (`allegro/slugs-v2/`)

| | |
|---|---|
| Upstream | SLUGS v2, by the UCSC Autonomous Systems Lab |
| Source | [gottlieb/SLUGS](https://github.com/gottlieb/SLUGS), `hardware/full_slugs2_and_2_1_with_all_library_pads/SLUGS_V2/`, commit `f812d3ce` |
| Licence | MIT (`allegro/slugs-v2/LICENSE`, the repo's own) |
| Copyright | (c) 2009 UCSC Autonomous Systems Lab |
| Taken | 2026-11-08 |
| Files | `allegro/slugs_v2.brd`, Capture's netlist for it (`pstxnet.dat`, `pstchip.dat`, `pstxprt.dat`), the schematic `SLUGS_V2.DSN`, the copper, mask and silk films and drill file in `allegro/board_files/`, `photoplot.log`, `art_param.txt`, `nc_param.txt`, and the differential-pair rule script `slugs_v2_diffpair.do` |
| Modifications | **None.** |
| Not included | the SLUGS 2.1 board beside it, Allegro's numbered backups (`,1`), the padstack and symbol libraries, logs and the films in `board_files/gerber_exported/` |

`.brd` header `00 02 13 00`. `photoplot.log` records Allegro 16.0p002, so that header comes from 16.0.

### Parallella-I revD (`allegro/parallella/`)

| | |
|---|---|
| Upstream | Parallella-I, by the Parallella Foundation |
| Source | [parallella/parallella-hw](https://github.com/parallella/parallella-hw), `parallella/src/` and `parallella/mfg/`, commit `a6bcdf84` |
| Licence | CC BY-SA 3.0 US (`allegro/parallella/LICENSE`, the repo's own, the same file as `cadence/parallella-parasdr/LICENSE`) |
| Copyright | (c) 2016 Parallella Foundation |
| Taken | 2026-11-08 |
| Files | `src/parallella_layout.brd`, the Capture schematic `src/parallella_schematic.dsn`, and the two manufacturing packages `mfg/parallella_assy_data.zip` and `mfg/parallella_fab_data.zip` |
| Modifications | **None.** The packages ship as upstream zips them. |
| Not included | the BOM spreadsheet, PDFs, photos, datasheets, and the earlier boards under `archive/` |
| Added | `design.yaml`, agni's descriptor (Apache-2.0). It names the Capture schematic as the entry, and leaves the board out until agni reads its Allegro release (agni issue 1355) |

`.brd` header `03 0c 13 00`. The board names itself `PARALLELLA-I_revD`, and every one of the 552
designators in the placement report is in it. The packages hold the revD ODB++ job Allegro wrote
(`parallella-i_revd.odbjob.tgz`), its IPC-356 netlist, a FABMASTER file, `place.rpt`, `sympin.rpt`,
and the copper films. The board embeds `SPB_16.3` library paths, so the header may be shared by 16.3
and 16.4.

### ADALM1000 (`allegro/adalm1000/`)

| | |
|---|---|
| Upstream | ADALM1000 (M1K), by Analog Devices |
| Source | [analogdevicesinc/m1k-cad](https://github.com/analogdevicesinc/m1k-cad), `cadence/08_037760d.brd` and `gerbers/`, commit `9432bcc7` |
| Licence | CC BY-SA 3.0 Unported (`allegro/adalm1000/LICENSE`, the repo's own, for the device in aggregate) |
| Copyright | Analog Devices; contributors in `CONTRIBUTORS.md` |
| Taken | 2026-11-08 |
| Files | `cadence/08_037760d.brd`, every file in `gerbers/` (copper films, drill, IPC-356 netlist, `photo.log`), `BOM.csv`, `CONTRIBUTORS.md` |
| Modifications | **None.** |
| Not included | `cadence/artwork.brd`, a second copy saved for artwork, and the PDF schematic |

`.brd` header `03 10 13 00`. `photo.log` records Allegro 16.5S052, and the IPC-356 netlist names
`08_037760d.brd`, so it is this board's.

## Cadence exports (`cadence/`)

These are designs as Cadence's tools exported them, in formats agni reads today. Each has a
`design.yaml` that names the export as its entry, so the `cadence` mount serves it like a board.

### Parallella parasdr (`cadence/parallella-parasdr/`)

| | |
|---|---|
| Upstream | Parallella parasdr, a software-defined radio board from the Parallella project |
| Source | [parallella/parallella-hw](https://github.com/parallella/parallella-hw), `parasdr/mfg/parasdr_ipc2581.xml`, `parasdr/mfg/parasdr_odb++.xml` and `parasdr/src/parasdr_layout.brd`, commit `a6bcdf84` |
| Licence | CC BY-SA 3.0 US (`cadence/parallella-parasdr/LICENSE`, the repo's own) |
| Copyright | (c) 2016 Parallella Foundation |
| Taken | 2026-11-05 |
| Modifications | **None.**  Every file is byte-identical to upstream. |
| Not included | Gerbers, and the repo's four Allegro ODB++ jobs for its other boards |
| Added | `design.yaml`, agni's descriptor (Apache-2.0) |

`parasdr_ipc2581.xml` is IPC-2581 revision B. Its header names `<SoftwarePackage name="Allegro"
vendor="Cadence">`. agni reads 404 components, 157 nets and 19 layers. `parasdr_odb++.xml` holds the
same board as ODB++X (ODX). "UNDISCLOSED Allegro SPB16.6" wrote it on 2014-08-22. agni reads it
(panyam/agni#1372), and its tests hold the two exports to each other. `parasdr_layout.brd` is the board
both were exported from, `.brd` header `03 15 13 00`, which is Allegro 16.6. It moved here from
`allegro/parallella-parasdr/` in v0.1.11, so it ships in `cadence-exports` beside its two exports, and
agni's 16.6 reader is held to them (panyam/agni#1388).

### Clay R6 (`cadence/clay-r6/`)

| | |
|---|---|
| Upstream | Clay, revision 6, by Michael Gubbels |
| Source | [ah-cog/Clay](https://github.com/ah-cog/Clay), `Circuit/R6_1/CLAYR6.EDF`, `Circuit/R6_1/allegro/CLAYR6.brd`, `Circuit/R6_1/allegro/pstxnet.dat`, and `Circuit/R6_1/CLAYR6.DSN` with the ten block `.DSN` files it places, at their upstream paths, commit `31a84237` |
| Licence | MIT (`cadence/clay-r6/LICENSE`, the repo's own) |
| Copyright | (c) 2014 Michael Gubbels |
| Taken | 2026-11-05 |
| Modifications | **None.**  Every file is byte-identical to upstream. |
| Not included | the `.opj` projects, the `.DBK` backups, the top-level `SOFT_PWR_SW.DSN` that no block names, the earlier `pstxnet.dat` revisions, the earlier revisions' boards and Gerbers, and the firmware |
| Added | `design.yaml`, agni's descriptor (Apache-2.0) |

EDIF 2.0.0 from OrCAD Capture: `program "cap2edif"`, `dataOrigin "OrCAD Capture"`, SPB 16.60. agni
reads 74 components and 52 nets. `CLAYR6.brd` (added 2026-11-05, SHA-256 `31784808...5f694f`) is the
Allegro board, header `03 15 13 00`, which is Allegro 16.6.

The EDIF is not the board's second view. Capture wrote it on 2016-02-08, and `cap2edi.log` upstream
warns that the hierarchy lost occurrences. It holds only the top page, with each hierarchical block as
a part, since each block's sheets live in a `.DSN` of their own. Its designators also name other
parts than the board's do. J7 is a two-pin part in the EDIF and the JTAG header on the board.

`pstxnet.dat` (added in v0.1.11, SHA-256 `1f7f1612...61461`) is the second view. Capture's netlister
wrote it on 2016-03-06, and upstream committed it with the board in `6ab7c5d2`. It is the expanded
netlist Allegro imports, one `NODE_NAME <ref> <pin>` line per pin under each `NET_NAME`. 552 of its
571 pins sit on the same net on the board. Seven of the other 19 are no-connect pins, which Capture
gathers on a net named `NC`. Eight are on C2, TP24 and TP25, which the board does not place yet, and
on the two WiFi nets they join. Four are R9's and U5's buzzer pins, which the netlist moved after the
board was saved. agni's tests hold the board read to it (panyam/agni#1388).

`CLAYR6.DSN` (added in v0.1.12, SHA-256 `e993006f...dc651`) is the design OrCAD Capture saved, a
Microsoft compound file. It places ten hierarchical blocks. Each block names its own `.DSN` by a path
relative to the top file, such as `.\MPU9250\MPU9250.DSN`, and each sits at that path here. One
block names `.\SOFT_PWR_SW\SOFT_PWR_SW.dsn` in lower case for a file spelled `.DSN`. The top
file's `Hierarchy` stream holds every block's designators, the ones the board uses. That table is
what the EDIF lost. agni reads the whole hierarchy from these files and holds it to `pstxnet.dat`
(panyam/agni#1399). Upstream last changed the top file on 2016-03-16, after the board, and the
block files on 2016-02-08. Since v0.1.13 `design.yaml` names `CLAYR6.DSN` as the entry and
`CLAYR6.brd` as its companion, now that agni reads a `.DSN` (panyam/agni#1405, #1412).

## Boards fetched from upstream (`remote/`)

These boards' repos carry no LICENSE file, so nothing grants this repo the right to redistribute
them, and it does not. `remote/remote.pin` names each file by its URL at a fixed commit and its
sha256, and `make remote` (hack/fetch_remote.sh) downloads it from the publisher into a local cache,
then into `remote/<board>/`. No file under `remote/` but the pin is ever committed, and `make verify`
fails if one is. Should a publisher add a licence, the board moves into a shipped folder.

BeagleBoard.org publishes these designs openly, and OSHWA certified the BeagleBone Black
(US000236, documentation CC BY-SA). Each SRM licenses the manual under CC BY-SA 3.0, which covers
the document, not the design files.

### BeagleBoard-X15 rev B1 (`remote/beagleboard-x15/`)

| | |
|---|---|
| Upstream | BeagleBoard-X15, by BeagleBoard.org |
| Source | [beagleboard/beagleboard-x15](https://github.com/beagleboard/beagleboard-x15), `BEAGLEBOARD_X15_REVB1_CAD.zip` and `BEAGLEBOARD_X15_Gerbers.zip`, commit `0e2a7d17` |
| Licence | none stated in the repo |
| Fetched | the board `BB_X15_revB1_public.brd` and the Gerbers, drill and logs in `X15_Gerbers/` |

`.brd` header `04 15 13 00`, Allegro 16.6. agni reads 1094 components and 855 nets, and the board
declares 46 differential pairs and 8 match groups.

### BeagleBone rev C2 (`remote/beaglebone-revc2/`)

| | |
|---|---|
| Upstream | BeagleBone (the original white board), by BeagleBoard.org |
| Source | [beagleboard/BeagleBone](https://github.com/beagleboard/BeagleBone), `BEAGLEBONE_REVC2_PCB.zip` and `BEAGLEBONE_REVC2_MFG.zip`, commit `83e52367` |
| Licence | none stated in the repo |
| Fetched | `BEAGLEBONE_REVC2.brd`, and the manufacturing package with its zips unpacked: the Allegro extract, the ODB++ job, the IPC-356A netlist, Gerbers, drill, a CircuitCAM export and the placement spreadsheet |

`.brd` header `03 0c 13 00`, Allegro 16.4, which agni does not read yet (panyam/agni#1355). The
extract, ODB++ job and netlist are this board's second views.

### BeagleBone Black rev B4 (`remote/beaglebone-black-revb4/`)

| | |
|---|---|
| Upstream | BeagleBone Black, by BeagleBoard.org |
| Source | [beagleboard/BeagleBone-Black-RevA5C](https://github.com/beagleboard/BeagleBone-Black-RevA5C), `BBB_PCB.zip`, commit `912f7f16` |
| Licence | none stated in the repo |
| Fetched | `BeagleBone_Black_RevB4_NOLOGO.brd` and the manufacturing package: IPC-356A netlist, CDC2FAB export, Gerbers and drill |

`.brd` header `03 0c 13 00`, Allegro 16.4.

### KiCad's 3D models (`remote/kicad-models/`)

| | |
|---|---|
| Upstream | KiCad's 3D model library, by the KiCad library team |
| Source | [kicad/libraries/kicad-packages3D](https://gitlab.com/kicad/libraries/kicad-packages3D), tag `10.0.6`, commit `e62ed1fc` |
| Licence | CC-BY-SA 4.0, with an exception for designs that use the library |
| Fetched | the STEP models that Cynthion, Glasgow and MNT Reform name and KiCad 10's library still has, and the `.wrl` mesh beside each from tag `9.0.0`, commit `d5db5cea` |

The KiCad boards above name each part's 3D model, and agni takes the part's height from it (agni
issue 1652). The repo tracks only their pin, and `make remote` fetches them. A release also ships
them, as the `kicad-models` tarball with `remote/kicad-models.LICENSE.md`, since the licence allows
it with attribution and under the same licence. agni's docs build fetched them one file at a time from
gitlab.com and was rate-limited (agni issue 2625). Each file
hashes the same as KiCad 10.0.6's installed library. KiCad 10 ships STEP only, so each model's `.wrl`
mesh comes from KiCad 9.0.0. agni draws those meshes in its stack view (agni issue 1652).

With them, agni gives a height to 213 of Glasgow's 265 parts, 279 of Cynthion's 348 and 467 of MNT
Reform's 529. The rest name models that KiCad 10's library no longer has, or that sit beside the
board and its repo does not ship. Jetson names Antmicro's own library through `${ANT3DMDL}`, so it
gets none yet. RoyalBlue54L's board file does not parse (agni issue 681), so its models are left out.

### Antmicro's 3D models (`remote/antmicro-models/`)

| | |
|---|---|
| Upstream | Antmicro's hardware components library |
| Source | [antmicro/hardware-components](https://github.com/antmicro/hardware-components), `gltf-models/`, each model's `LOD2/` version, commit `2efa3967` |
| Licence | Apache-2.0 |
| Fetched | the glTF model, with its `.bin`, for each of Jetson's model names the library has |

Jetson's board names each part's model as `${ANT3DMDL}/<name>.step`, and Antmicro does not publish
that STEP library. It publishes glTF models of the same parts, and agni reads the glTF beside each
named `.step` (agni issue 1687). 48 of Jetson's 67 model names have one, covering 938 of its 1011
parts. The pin takes Antmicro's LOD2 version of each, with about a third of the triangles, since agni
draws them in its stack view (agni issue 1652). Each LOD2 extent is within 0.04 mm of the full model's.
The licence would let this repo ship them. They are fetched instead, because they come to about 16 MB.

## Datasheets fetched from their publishers (`remote/datasheets/`)

A datasheet is never committed here. `remote/datasheets.pin` names each one by the URL of one
revision and its sha256, and `make remote` downloads it into `remote/datasheets/<part>/`, through the
same cache the remote boards use. A running agnids reads them as a test bed (agni issue 1715). A team
keeps its own PDFs the same way, outside any repo.

### RP2040 (`remote/datasheets/rp2040/`)

| | |
|---|---|
| Publisher | Raspberry Pi Ltd |
| Document | RP2040 Datasheet, RP-008371-DS-2, build version `4c5ccacb2c2f`, build date 19 November 2026 |
| Source | `https://pip-assets.raspberrypi.com/categories/814-rp2040/documents/RP-008371-DS-2-rp2040-datasheet.pdf` |
| Licence | CC BY-ND 4.0, as the document's colophon states ("©︎ 2022-2026 Raspberry Pi Ltd") |
| For | `boards/rp-micro/` U1 |

CC BY-ND allows sharing the document unchanged with attribution, so a mirror could stand in if the
URL ever stops serving this revision. Nothing here changes it or ships it. A doc-IR derived from it
stays in the agnids work folder that derived it.

## Later revisions (`revisions/`)

A later revision of a board above, so agni can compare two real revisions of one design. Each ships
in the `revisions` tarball rather than in `oracle-corpus`, since each is about the size of its
board's entry there, and only a demo or a revision example reads it.

### Jetson AGX Thor baseboard, rev 1.1.2 (`revisions/jetson-agx-thor-baseboard-1.1.2/`)

| | |
|---|---|
| Upstream | Antmicro, baseboard for NVIDIA Jetson AGX Thor, rev 1.1.2 (the schematic's title block says 1.1.2, dated 2026-04-15) |
| Source | [antmicro/jetson-agx-thor-baseboard](https://github.com/antmicro/jetson-agx-thor-baseboard), repo root, commit `3411086e` ("Revision bump") |
| Licence | Apache-2.0 (`revisions/jetson-agx-thor-baseboard-1.1.2/LICENSE`, the repo's own) |
| Copyright | (c) 2025-2026 Antmicro |
| Taken | 2026-11-12 |
| Modifications | **None.**  Design files are byte-identical to upstream at that commit. |
| Not included | the `img/` renders. Upstream has no `level_shifter_x8.kicad_sch` or `usb.kicad_sch` at this commit, and no sheet of 1.1.2 references them, so the folder holds two fewer sheets than rev 1.1.0's |
| Added | `design.yaml`, agni's descriptor (Apache-2.0), matching rev 1.1.0's so the two read the same way |

Rev 1.1.0 is `boards/jetson-agx-thor-baseboard`. Between them Antmicro moved the fan's PWM to a new
regulator on the DCDC sheet, reworked the input power path, added a recovery and reset header (J21)
and test points on the power rails, and changed some capacitors from 0402 to 0603. Rev 1.1.3 is
`revisions/jetson-agx-thor-baseboard-1.1.3`, below.

### Jetson AGX Thor baseboard, rev 1.1.3 (`revisions/jetson-agx-thor-baseboard-1.1.3/`)

| | |
|---|---|
| Upstream | Antmicro, baseboard for NVIDIA Jetson AGX Thor, rev 1.1.3 (the schematic's title block says 1.1.3, dated 2026-06-24) |
| Source | [antmicro/jetson-agx-thor-baseboard](https://github.com/antmicro/jetson-agx-thor-baseboard), repo root, commit `8e087f4f` ("Bump version on schematic to 1.1.3") |
| Licence | Apache-2.0 (`revisions/jetson-agx-thor-baseboard-1.1.3/LICENSE`, the repo's own) |
| Copyright | (c) 2025-2026 Antmicro |
| Taken | 2026-11-12 |
| Modifications | **None.**  Design files are byte-identical to upstream at that commit. |
| Not included | the `img/` renders and the `doc/` folder |
| Added | `design.yaml`, agni's descriptor (Apache-2.0), matching rev 1.1.0's so the revisions read the same way |

Upstream's current revision, and the corpus's first board saved by KiCad 10, which keeps bus
aliases in the `.kicad_pro` rather than in the schematic. agni reads them from there since agni
issue 1560. Over 1.1.2 it adds 23 parts and drops 3.

## Reciprocal licences

Suppose someone distributes a MODIFIED design under a strongly reciprocal licence (CERN-OHL-S, GPL),
or a product made from one. That licence obliges them to release their changes under the same terms.
This repo redistributes the designs unmodified, with their licence, and every one of these licences
allows that. agni reading a design in a test doesn't make agni a modification of it, or a product of
it. So reciprocal boards are accepted. This reverses the earlier exclusion of `cm5_minima`, which can
be added the same way.

## Boards not included

These designs were considered and left out.  They're recorded here so nobody repeats the survey.

| board | reason |
|---|---|
| `pic_programmer`, `complex_hierarchy`, `video`, `interf_u`, `kit-dev-coldfire-xilinx_5213` | no LICENSE file, so nothing grants redistribution |
| `stickhub` | CC BY-NC-SA, NonCommercial |
| `openair-max` | CC BY-SA, left out as reciprocal before "Reciprocal licences" above reversed that rule |
| Framework Laptop expansion cards | CC-BY-4.0 and fine to ship, but KiCad 5 format, which agni does not read |
| LimeSDR-USB 1v4 (ASCII and binary `.PcbDoc`) | CC-BY 3.0 and fine to ship, left out for size (64MB). The OpenSpeechPlatform pairs cover the same case |

If a test needs one of these, it should read it from a local KiCad installation. When the file is
absent, the test should skip loudly, never silently.

## team/

Ours, under Apache-2.0, not taken from anyone.  `team/team.seed` lists the projects, series and
revisions agni's `make team-seed` pushes, by their folders in this repo.  `team/projects/jetson`
adapts agni's `examples/jetson-project` config.  `team/projects/open-hardware` is a generic house
style.  Neither carries a design file.

| File | Where it came from |
|---|---|
| `team/corpus/sic431.textproto` | Facts transcribed by hand from Vishay's SiC431 datasheet, Document Number 74589, S18-0866-Rev. D, 27-Aug-2018, each row citing its page and table.  The board's schematic links the datasheet. |
| `team/corpus/nts0102gt.textproto`, `team/corpus/nts0104bq.textproto` | Copied from agni's `examples/jetson-project/params`, where they are Apache-2.0: facts transcribed by hand from NXP's NTS0102 (Rev. 4, 23 January 2013) and NTS0104 (Rev. 3, 3 January 2012) datasheets, each row citing its page and table. |
| `team/corpus/grm155r61h104ke14d.textproto` | Facts transcribed by hand from Murata's reference sheet GRM155R61H104KE14-01A (catalog as of Jun. 16, 2026), page 2's Rated Value table, for agni issue 2639. |
| `team/corpus/cl05b104kb5nnnc.textproto` | Facts transcribed by hand from Samsung Electro-Mechanics' CL05B104KB5NNNC specification reference sheet, issued Apr. 11, 2024, page 1, for agni issue 2639. |
| `team/corpus/index.yaml` | The listing of Vishay's SiC431 and SiC437 datasheets (Document Numbers 74589 and 75921), Murata's GRM155R61H104KE14 reference sheet and Samsung's CL05B104KB5NNNC reference sheet: their numbers, revision dates, titles, ordering codes and download URLs, as each vendor publishes them.  It holds no PDF. |
| `team/projects/jetson/profiles/fan.yaml` | Ours.  It names the fan header's nets as `boards/jetson-agx-thor-baseboard` draws them. |
| `team/projects/jetson/queries/bring-up.yaml` | Ours. |
| `team/overlay/boards/glasgow-revC3/bom.csv` | Exported from `boards/glasgow-revC3/glasgow.kicad_sch` with KiCad 10.0.6's `kicad-cli sch export bom`, grouped by MPN, with DNP parts left out and the columns renamed to the house template.  It carries the schematic's `MPN` and `Mfg` fields, so it falls under Glasgow's 0BSD. |
