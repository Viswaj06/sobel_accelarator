# sobel_accelarator

A parallel Sobel edge-detection hardware accelerator implemented in Verilog/SystemVerilog with a direct memory-mapped interface for FPGA prototyping on the TUL PYNQ-Z2 (`xc7z020clg400-1` Zynq-7000 SoC).

## Overview

This project accelerates 2D Sobel gradient computation in programmable logic using 8 parallel 3×3 MAC lanes (`PAR = 8`), an internal sliding-window generator (`window_gen_3x3`), and an addressable output buffer (`output_buffer`), controlled via direct memory-mapped write/readback and scan-control ports in `fpga_top.sv`.

* **Target Board:** TUL PYNQ-Z2 (`xc7z020clg400-1`)
* **HDL:** Verilog / SystemVerilog (`fpga_top.sv` and supporting RTL modules)
* **Interface:** Direct memory-mapped ports (`wr_en`, `wr_addr`, `wr_data`, `start`, `busy`, `done`, `buf_rd_addr`, `buf_rd_data`)
* **Toolchain:** AMD Vivado (and RTL simulation tools such as ModelSim / QuestaSim)

## Repository Structure

* `Experiment-4-Intermediate/Documentation/` — Project documentation
* `Experiment-4-Intermediate/Images/` — Input test images, processed edge-detected outputs, and waveform/architecture screenshots
* `Experiment-4-Intermediate/RTL/` — Synthesizable Verilog/SystemVerilog source files for the Sobel compute core, window generator, output buffer, and top-level wrapper
* `Experiment-4-Intermediate/Simulation/` — Simulation outputs, waveforms, and transcripts
* `Experiment-4-Intermediate/Testbench/` — Testbenches for functional verification of the Sobel accelerator

## Getting Started

1. **Simulate the design:**
   * Load the source files from `RTL/` and the testbench from `Testbench/` into your simulator (Vivado Simulator, QuestaSim, or ModelSim).
   * Run the simulation and verify the generated edge-detection outputs and waveforms in `Simulation/` / `Images/`.
2. **Synthesize and implement for FPGA:**
   * Create a Vivado project targeting the PYNQ-Z2 part (`xc7z020clg400-1`).
   * Add the synthesizable files from `RTL/` (with `fpga_top.sv` as the top-level module) along with your board constraints (`.xdc`).
   * Run synthesis, implementation, and bitstream generation, then deploy the bitstream to the PYNQ-Z2 board.

## Design Notes & Trade-offs

* **Hardware acceleration vs. software:** Computing Sobel horizontal and vertical gradients in parallel in programmable logic increases pixel throughput compared to pure CPU execution, at the cost of FPGA slice/BRAM/DSP utilization.
* **Direct memory-mapped vs. SoC bus:** `fpga_top.sv` exposes direct memory-mapped write/readback and scan-control ports for simple RTL simulation and integration; connecting directly to the Zynq PS over AXI requires wrapping `fpga_top.sv` in an AXI-Lite or AXI-Stream/DMA interface.
* **Self-contained prototyping:** Built around the PYNQ-Z2 board and test image data without requiring external add-on sensor modules.
