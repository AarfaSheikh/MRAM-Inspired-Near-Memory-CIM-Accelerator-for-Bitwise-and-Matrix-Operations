# MRAM-Inspired-Near-Memory-CIM-Accelerator-for-Bitwise-and-Matrix-Operations
This project implements a synthesizable MRAM-inspired compute-in-memory (CIM) accelerator in SystemVerilog. Since true MRAM CIM relies on analog device physics and array-periphery co-design, this work models a digital architectural abstraction of CIM behavior rather than transistor-level in-array computation.

____
The design consists of:

- an MRAM-like memory array

- a CIM controller with FSM

- a request/response handshake interface

- a restricted compute engine supporting operations that are architecturally meaningful for CIM exploration


Supported operations include:

- memory read/write

- bitwise OR / XOR / 

- arithmetic ADD / MUL

- vector-style DOT product

- small packed 2x2 matrix multiplication


The architecture is meant for:


- RTL design practice

- accelerator modeling

- architecture exploration

- functional verification

- comparison between conventional memory access and CIM-inspired command execution

---
This project does not claim transistor-accurate MRAM array computation. Instead, it provides a synthesizable CIM-style memory-compute subsystem suitable for ASIC/FPGA-oriented study.
