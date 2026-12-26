# mac_m2_fpga_dev

FPGA development experiments on an M2 Mac using open-source tools.

## Toolchain

The following tools were detected on this Mac on 2026-12-26:

| Tool | Status | Version |
| --- | --- | --- |
| Yosys | Installed | 0.72+post |
| nextpnr-ice40 | Installed | Version not reported by `--version` |
| openFPGALoader | Installed | 1.2.0 |
| Icarus Verilog (`iverilog`) | Installed | 13.0 (stable) |
| Homebrew | Installed | 7.0.22 |
| Verilator | Installed | 5.054 |
| GHDL | Installed | 6.1.0 |
| nextpnr-ecp5 | Not found on PATH | — |
| nextpnr-gowin | Not found on PATH | — |
| GTKWave | Not found on PATH | — |

Check tool availability and versions with `command -v <tool>` and the tool's version option. Individual experiment directories should document any additional board-specific tools or setup.

Source `/opt/openxc7/export.sh` to add the installed GHDL executable to `PATH`.

## openXC7 Installer Source

- Git repository: [openXC7/toolchain-installer](https://github.com/openXC7/toolchain-installer)
- Local checkout: `~/toolchain-installer`

## Board Examples

- [Arty S7-50 blinky](boards/arty-s7-50/blinky/README.md) — builds a Spartan-7 bitstream with the openXC7 toolchain.
- [Arty S7-50 RGB demo](boards/arty-s7-50/rgb_demo/README.md) — builds `RGB_controller` for both onboard RGB LEDs.
- [Arty S7-50 DDR3 demo](boards/arty-s7-50/ddr3/README.md) — builds an UberDDR3 startup calibration and memory-check demo for the onboard DDR3L.
- [Arty S7-50 RISC-V Hello World](boards/arty-s7-50/riscv/README.md) — builds a PicoRV32 RV32I system with a memory-mapped USB-UART console using the openXC7 flow.
