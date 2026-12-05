# sobel_accelarator

A parallel Sobel edge-detection hardware accelerator implemented in Verilog with an AXI-Lite interface for FPGA prototyping on the TUL PYNQ-Z2 (`xc7z020clg400-1` Zynq-7000 SoC).

## Overview

This project accelerates 2D Sobel gradient computation in programmable logic while communicating with the processing system over an AXI-Lite interface.

* **Target Board:** TUL PYNQ-Z2 (`xc7z020clg400-1`)
* **RTL Language:** Verilog
* **Bus Interface:** AXI-Lite
* **Toolchain:** AMD Vivado (and simulation/verification tools such as ModelSim / QuestaSim)

## Repository Structure

Update the list below to match the exact files inside this folder:

* `rtl/` — Verilog source files for the Sobel compute core, line buffers/window logic, and AXI-Lite slave interface
* `tb/` — Testbenches for functional simulation and verification
* `constraints/` — Board constraints (`.xdc`) for `xc7z020clg400-1`
* `docs/` — Notes, block diagrams, or build logs

## Getting Started

1. **Create or open your Vivado project** targeting the PYNQ-Z2 part (`xc7z020clg400-1`).
2. **Add source and constraint files** from this repository to the project.
3. **Run simulation** first to verify Sobel filter output against expected reference values.
4. **Synthesize, implement, and generate the bitstream** in Vivado, then deploy to the PYNQ-Z2 board.

## Notes & Trade-offs

* **Hardware acceleration vs. software:** Parallelizing window/gradient operations in PL speeds up pixel processing compared to pure CPU execution, at the cost of FPGA slice/BRAM/DSP resources and AXI-Lite control overhead.
* **Self-contained prototyping:** Designed around the PYNQ-Z2 platform without relying on external add-on sensor boards that require separate power rails.
