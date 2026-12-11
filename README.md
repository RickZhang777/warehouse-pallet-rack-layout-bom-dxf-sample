# Warehouse Pallet Rack Layout, BOM and DXF Sample

This pack contains one L-shaped warehouse layout for single-depth selective pallet racks. Use the PDF to review the plan, the CSV to check the materials subtotal, and the DXF to inspect the same geometry in CAD.

> **Scope**
>
> Preliminary 2D selective rack layout & material estimate only. Anchors, wire decking, row spacers, and engineering or code items are excluded. Not for permit or construction use.

## Sample files

| File | Contents |
| --- | --- |
| [2-page layout and quote PDF](sample-pack/palletrackplan-l-shape.pdf) | Page 1 shows the plan, dock and column exclusions, and a schematic rack elevation. Page 2 lists the counted materials, unit prices, line amounts, pallet positions, and materials subtotal. |
| [Priced BOM CSV](sample-pack/palletrackplan-l-shape.csv) | Spreadsheet-ready material rows with item, SKU, quantity, unit price, and line amount. The sample uses USD prices of $220 per frame and $45 per beam. |
| [Layered ASCII DXF](sample-pack/palletrackplan-l-shape-mm.dxf) | AutoCAD 2007 ASCII DXF (`AC1021`) with six named layers. This file uses millimeters (`$INSUNITS = 4`). The PalletRackPlan exporter also supports inches (`$INSUNITS = 1`). |

The files come from the public L-shape sample. The repository copies use revised scope notices and retain the source geometry, quantities, and prices.

## Open and check the DXF

Open the DXF in AutoCAD LT, DraftSight, LibreCAD, or QCAD Professional. For QCAD Community Edition, save an R2000 copy in an editor that supports both versions. Zoom to extents, confirm the drawing units, and use endpoint snaps to measure the overall dimensions before importing the plan into another drawing. The sample measures 28,000 mm by 19,500 mm, or approximately 1,102.3622 in by 767.7165 in.

| Layer | What it shows |
| --- | --- |
| `WALLS` | L-shaped warehouse boundary |
| `OBSTACLES` | Dock-door exclusion and two column footprints |
| `RACK_FRAMES` | Bay side edges across the depth of the rack |
| `RACK_BEAMS` | Bay footprint edges along the beam direction |
| `AISLES` | Reserved pick aisle outlines |
| `DIMENSIONS` | Overall X and Y labels and the preliminary-use notice |

The rack layers draw bay footprint edges. Use the run count below to reconcile shared upright frames with the quote. For a walkthrough of the CAD and file checks, see the [warehouse rack drawing and DXF guide](https://palletrackplan.com/guides/warehouse-rack-drawing-dxf).

## Count frames and beams by continuous run

A run is an uninterrupted sequence of bays. For `R` runs, let `b_i` be the number of bays in run `i`, `B = b_1 + ... + b_R` the total bay count, and `L` the number of beam levels per bay.

- `Upright Frames = B + R`. A run of `k` bays has two end frames and `k - 1` shared interior frames, for `k + 1` frames in all. Counting `2 * B` counts each shared interior frame twice. Applying `row_bays + 1` to a whole row misses one end frame per break when a column exclusion, dock clearance, or cross aisle splits that row into separate runs.
- `Beams = 2 * L * B`. Each bay uses a pair of beams at each modeled beam level.
- Pallet positions equal the number of bays times the beam levels times the pallets per level. Floor-level positions are excluded.

In the sample, 19 bays in 5 runs require 24 upright frames. Three beam levels give 114 beams and, at two pallets per level, 114 pallet positions. The materials subtotal is `(24 * $220) + (114 * $45) = $10,410`.

For the pallet fit equation and worked example, see the [Pallet Rack Calculation Rules](https://palletrackplan.com/calculation-rules).

Check a different warehouse footprint, rack spacing, or User-Defined Back-to-Back Clearance in the [PalletRackPlan layout calculator](https://palletrackplan.com/).

## License

[MIT](LICENSE)
