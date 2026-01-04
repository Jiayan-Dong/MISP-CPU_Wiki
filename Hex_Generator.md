# Hex generator

The hex generator is included to create your own benchmark. Linker script (mips.ld) and initial assembly (start.s) are provided to generate the object file, disassembly, and then hex files which can be loaded into DUT though the testbench.

To create your own benchmark, write a *.c* file similar to *esift2.c* under hex_generator. Make sure to have a function *begin* as the start point, and exit the program with custom instruction defined in *custom_inst.h*.