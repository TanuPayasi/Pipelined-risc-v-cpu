# pipelined-risc-v-cpu

5-stage pipelined RV32I core in Verilog, with hazard detection, forwarding, and branch resolution.

## Status
Scaffolding in progress. RTL, testbench, and docs to follow.

## Planned structure
- rtl/        core datapath modules (alu, regfile, control, hazard unit, forward unit, pipeline)
- sim/        testbench, sample program (asm + hex)
- tools/      assembler used to build sim/program.hex from sim/program.asm

## Tools
- Icarus Verilog (iverilog + vvp) for simulation
- GTKWave for waveform viewing
