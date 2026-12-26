# Commodore 64 for KriSTer (AMD Kria KV260)

KV260 port of **Commodore 64** (`c64`) built on the [`KriSTer-devel`](https://github.com/KriSTer-devel) FPGA framework.

## Verification Status

- **Category:** Computer
- **Status:** **BUILT — BITSTREAM READY (AWAITING LIVE HDMI TEST)**
- **Live HDMI Output:** iecdrv_bitmem + opl3_mem xpm_memory_tdpram BRAM fixes applied; pending live HDMI capture
- **Test Media:** Pending live KV260 HDMI verification *(no ROMs or BIOS files are included in this repository)*
- **PLL:** VCO `945.833 MHz` (err `0.0017%`)

## Upstream Attribution

- **Upstream MiSTer Core:** [https://github.com/MiSTer-devel/C64_MiSTer](https://github.com/MiSTer-devel/C64_MiSTer)
- **Upstream Commit:** `ba3d7934d4e1`

## Repository Layout

- `rtl/` — KV260-ported HDL sources (`pll.sv`, `emu_patched.sv`, `kv260_core_emu_adapter.sv`, and Vivado-patched upstream RTL)
- `kv260/` — Portable Vivado 2024.1 build Tcl (`build_c64_kv260.tcl`), clock-domain constraints (`core_async_clks.xdc`), drop-in core manifest (`c64.kvcore`), and `manifest.json`

## Building & Deploying

1. Clone the shared KriSTer base repositories alongside this core:
   ```bash
   git clone https://github.com/KriSTer-devel/Template_KriSTer.git
   git clone https://github.com/KriSTer-devel/Main_KriSTer.git
   git clone https://github.com/KriSTer-devel/C64_KriSTer.git
   ```
2. Clone the upstream MiSTer core at commit `ba3d7934d4e1`:
   ```bash
   git clone https://github.com/MiSTer-devel/C64_MiSTer.git C64_KriSTer/upstream
   git -C C64_KriSTer/upstream checkout ba3d7934d4e1
   ```
3. Run Vivado 2024.1 in batch mode:
   ```bash
   export KRISTER_TEMPLATE_DIR="$(pwd)/Template_KriSTer"
   export UPSTREAM_CORE_DIR="$(pwd)/C64_KriSTer/upstream"
   vivado -mode batch -source C64_KriSTer/kv260/build_c64_kv260.tcl
   ```
4. Deploy the generated `.bit.bin` and `kv260/c64.kvcore` using `Main_KriSTer` (`kv260-hps-daemon` / `kv260-menu`), providing your own legally obtained ROMs on `/media/fat/games`.

## License & Media Policy

This repository contains **source code only**. No copyrighted ROMs, BIOSes, bitstreams, or screenshots are distributed here. Upstream RTL retains its original open-source license from `https://github.com/MiSTer-devel/C64_MiSTer`.
