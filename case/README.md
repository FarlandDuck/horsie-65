# Case, plate, foam and weight (March - November 2023)

![Case render](case-render.png)

**The original Fusion 360 designs are probably lost** (they were on a deactivated school account).
These files are what survives. `bottom-case.stl` is the best record of the case shape.

| Path | What it is |
|---|---|
| `bottom-case.stl` | Bottom case, 330.3 x 120.7 x 27.4 mm, saved from the machining setup just before its third operation. A mesh, so it can be measured and traced but not edited like the original |
| `horsie-65.step` | 3D model of the bare board and its USB connector. All 217 unplated holes match the ordered board |
| `plate-half-v2.dxf` | Newest plate drawing (11 April 2023). Inches |
| `plate-half.dxf` | Earlier version (9 March 2023). Inches. Every line is drawn twice |
| `plate-full.dxf` | Plain full plate, 67 key cutouts, no stabilizer cutouts. Millimetres |
| `foam/` | Gasket, plate, PCB and case foam outlines. Inches. `casefoam2` is the later case foam |
| `weight/` | April 2023 weight setup (`.stl`), later steel weight and brass bar stock (`.step`) |
| `machining/` | CNC and waterjet programs, below |
| `case-render.png` | Render of the design (10 March 2023) |

## Machining

> **Don't run these as they are.** They were made for particular school machines, tools and
> fixtures. Use them as a record of how the parts were cut.

| Path | What it is |
|---|---|
| `machining/bottom-case/` | `0065`-`0067` first operation and fixes; `0165`, `0166` second; `0265` third. `before-op2.stl` is the part between the first two |
| `machining/top-case/` | `2065` operation 2, `2066` operation 3, `2067` and `2068` operations 4 and 5. `after-op1.stl` is the part after a first operation, still in its plate of stock |
| `machining/weight/` | October 2023 programs, matched to the weight by their 11.125 inch stock. Later versions seem to be partial re-runs |
| `machining/waterjet/` | `5065` is the plate. `1065` is probably the top case's first cut. `3060` is a single 12 inch cut, purpose unknown |

The school username was removed from the CNC program headers. Nothing else in them was changed.
