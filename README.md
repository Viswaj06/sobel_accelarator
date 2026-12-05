# sobel_accelarator

A parallel Sobel edge-detection hardware accelerator implemented in Verilog/SystemVerilog with an AXI-Lite interface for FPGA prototyping on the TUL PYNQ-Z2 (`xc7z020clg400-1` Zynq-7000 SoC).

## Overview

This project accelerates 2D Sobel gradient computation in programmable logic while interfacing with the processing system over AXI-Lite.

* **Target Board:** TUL PYNQ-Z2 (`xc7z020clg400-1`)
* **HDL:** Verilog / SystemVerilog (`fpga_top.sv` and supporting RTL modules)
* **Bus Interface:** AXI-Lite
* **Toolchain:** AMD Vivado (and RTL simulation tools such as ModelSim / QuestaSim)

## Repository Structure

* `Images/` — Input test images, processed edge-detected outputs, and waveform/architecture screenshots
* `RTL/` — Synthesizable Verilog/SystemVerilog source files for the Sobel compute core, windowing/line buffers, and AXI-Lite interface
* `Simulation/` — Simulation scripts, outputs, and intermediate verification files
* `Testbench/` — Testbenches for functional verification of the Sobel accelerator

## Getting Started

1. **Simulate the design:**
   * Load the source files from `RTL/` and the testbench from `Testbench/` into your simulator (Vivado Simulator, QuestaSim, or ModelSim).
   * Run the simulation and verify the generated edge-detection outputs and waveforms in `Simulation/` / `Images/`.
2. **Synthesize and implement for FPGA:**
   * Create a Vivado project targeting the PYNQ-Z2 part (`xc7z020clg400-1`).
   * Add the synthesizable files from `RTL/` (with `fpga_top.sv` as the top-level module) along with your board constraints (`.xdc`).
   * Run synthesis, implementation, and bitstream generation, then deploy the bitstream to the PYNQ-Z2 board.

## Design Notes & Trade-offs

* **Hardware acceleration vs. software:** Computing Sobel horizontal and vertical gradients in parallel in programmable logic increases pixel throughput compared to pure CPU execution, at the cost of FPGA slice/BRAM/DSP utilization and AXI-Lite control overhead.
* **Self-contained prototyping:** Built around the PYNQ-Z2 board and test image data without requiring external add-on sensor modules.
