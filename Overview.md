# Testbench Infrastructure Overview

<!-- TODO: Update diagram here as it seems to be from Arch before using Verilator -->

![alt text](doc/overall_diagram.svg)

## 
We use Verilator as our simulator (TODO put a link to tool source repo) and here're brief introduction of testbench infra under *baseline/mips_cpu*:

**verilator_main.cpp**: This is our main CPP executable. It has the following functions:
1. Create an instance of the DUT (*Vmips_core*) and the memory model and its driver (*Memory, MemoryDriver*)
2. Provide command line interface for different simulation mode (dump wave, debug mode, select benchmark, etc.)
3. Define DPI functions for various hardware events (*pc, ls, wb*) which we use to verify the correctness of the design, and general *stats_event* for performance monitoring. 
4. Print simulation result and perf stat.

**mips_core**: Systemverilog DUT.
1. Contain the top module (*mips_core*) and all sub-modules in 5-stage MIPS CPU.

**memory.cpp, memory.h**: CPP memory model.
1. Process memory request with AXI protocol.

**memory_driver.cpp, memory_driver.h**: Driver between CPP memory model and SV DUT.
1. *void consume(uint64_t time)*: Snap DUT memory interface, perform Systemverilog to C (v2c) conversion, and feed memory request to Memory model.
2. *void drive(uint64_t time)*: Peek CPP memory model status, perform C to Systemverilog (c2v) conversion, and drive memory respond to DUT.
3. *void drive_reset()*: Reset DUT memory interface.