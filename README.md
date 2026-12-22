# horsie-65

A 65% mechanical keyboard PCB: 67 keys, ATmega32U4, about 305 x 95 mm. USB comes in through a
separate Unified Daughterboard (C3) on a 4-pin JST-SR cable.

![Front](docs/board-front.png)
![Back](docs/board-back.png)

*Drawn from the manufacturing files; colours are illustrative.*

## Before you build this

This was a first project, shared as is, with no promise that it will work for you.

- The board was ordered, soldered and used, as shown in the videos.
- The case files are incomplete: the original CAD is probably lost. See [case/](case/README.md).
- The firmware was written for a 2022 version of QMK and may need changes for a current one.
- The repo was tidied up in December 2026. The board and schematic files weren't changed, but the
  project hasn't been reopened in KiCad since.

## Videos

1. [Designing, soldering and programming the PCB](https://www.youtube.com/watch?v=qXeD4k4cafE)
2. [Designing and machining the case](https://www.youtube.com/watch?v=AB50oG0tGfQ)

## The case

Machined 6061 aluminum, gasket mounted, powder coated. This is the bottom half:

![Bottom case, inside](docs/bottom-case-inside.png)
![Bottom case, underside](docs/bottom-case-underside.png)

## What was ordered

Version 1.0.0, ordered from JLCPCB on 12 May 2022. The files are in [`manufacturing/`](manufacturing):
`pcb.zip` is the upload package, and the loose files are its contents. They match
`horsie-65.kicad_pcb`. **Don't regenerate or overwrite them.**

## Files

| Path | What it is |
|---|---|
| `horsie-65.kicad_pcb` | Board layout |
| `horsie-65.sch`, `matrix.sch` | Schematic: controller, and key matrix |
| `horsie-65.pro`, `fp-lib-table`, `sym-lib-table` | KiCad project and library lists |
| `horsie-65-cache.lib` | Copy of every schematic symbol used. Keep it |
| `local.pretty/` | Logo footprints |
| `manufacturing/` | Gerber and drill files sent to JLCPCB |
| `firmware/` | QMK/VIA firmware |
| `case/` | Case, plate, foam and weight: [what's there](case/README.md) |
| `daughterboard/` | Order files for the USB daughterboard |
| `docs/` | Pictures, logo artwork, [parts list](docs/parts-list.csv) with LCSC part numbers, [costs](docs/costs.csv), [estimated cost per keyboard](docs/cost-per-keyboard.csv) |

## Opening it

Made with KiCad 5.1.4. The part libraries are submodules, so clone with:

    git clone --recurse-submodules https://github.com/FarlandDuck/horsie-65.git

Libraries: [MX_Alps_Hybrid](https://github.com/ai03-2725/MX_Alps_Hybrid.pretty),
[random-keyboard-parts](https://github.com/ai03-2725/random-keyboard-parts.pretty) and
[Unified Daughterboard](https://github.com/Unified-Daughterboard/UDB-C-Legacy), all by ai03.

## License

Copyright 2022-2023 Horsierer.

- **Hardware and everything not listed below:** [CERN-OHL-P-2.0](LICENSE). Use, change, make and
  sell it, but keep the notices and credit.
- **`firmware/`:** GPL-2.0-or-later. [License text](firmware/LICENSE).
- **`daughterboard/`:** ai03's Unified Daughterboard, [MIT](daughterboard/LICENSE).
- **Library submodules:** by ai03, under their own terms.
