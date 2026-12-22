# horsie65 firmware

QMK firmware with VIA support, last edited and built on 27 April 2023.

| File | What it is |
|---|---|
| `horsie65_via.hex` | Compiled firmware, ready to flash (bootloader: `atmel-dfu`) |
| `horsie65/` | QMK keyboard source. Copy it to `keyboards/horsie65` in a QMK checkout |
| `via-horsie65.json` | Keyboard definition to load in VIA |

Build with `make horsie65:via`. The source was written for QMK from May 2022, so a current
QMK version will probably need changes to it.

The `default` keymap uses a layout name (`LAYOUT_65_ansi_blocker`) that this keyboard doesn't
define, so it is not expected to build. Use `via`.
