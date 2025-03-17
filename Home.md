# RISCV-SV
Welcome to RISCV-SV, a SystemVerilog implementation of a RISC-V CPU designed for educational purposes.

The main objective of this project is to showcase a real CPU written in SystemVerilog, following modern programming techniques and clean code principles while also providing a fully functional RISC-V core that can be run on real FPGAs. 

This project is intended to be used by students who want to learn SystemVerilog, RISC-V or systems programming in general. 
The code is designed to be straightforward and easy to understand; with diagrams, guides and tools to aid in the usage and extension of the project.

# Tech used

The core itself is written in SystemVerilog, with code examples in the C programming language. 
Simulation, testing and verification are performed using [Verilator](https://github.com/verilator/verilator) for faster development cycles
along with a [Terasic DE10-Lite Board](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&No=1021) for real-world usage.

Programs can be written in C and compiled using the official [RISC-V GNU Toolchain](https://github.com/riscv-collab/riscv-gnu-toolchain). Since only the core is included with the project, the end user must provide a linker script, memory file and board support package that matches the system architecture.

An example Dockerfile, linker script and Makefile are provided as starting points. The Dockerfile will download the toolchain, compile GCC with the correct target triplet and compile C and ASM files into raw binaries that can be loaded to memory.

# Status

The core itself is still in development but around 40 opcodes from the base ISA already work. 
More effort will be dedicated to documenting the project itself and expanding the test suite.

