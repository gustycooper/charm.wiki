# CPU - An Introduction

## Introduction

A CPU is the heart of a computer. A **computer** _is_ _a machine that stores and manipulates information under the control of a changeable program_. The CPU executes a _changeable_ _program_, which _manipulates information_. Surprisingly, the manipulation that creates new information from existing information is mostly elementary school arithmetic: add, subtract, multiply, and divide. You tend to think of information as the data of a program - the variables that have integers, floating point numbers, strings, structures, etc; however, we consider the CPU instructions as information. Both instructions and data are stored in main memory as binary values. As we have learned from our study of C, data can be various sizes - 8-bits, 16-bits, 32-bits, etc. CPU instructions are fixed sizes (like 32-bits for each instruction) or variable sizes, depending upon the ISA. A RISC ISA has fixed sized instructions, and a CISC ISA has variable length instructions. Charm is a RISC IS, and all instructions are 32-bits. The CPU executes a continuous loop that never stops (until power is removed). The continuous loop does three things on each iteration. 

1. **fetch** an instruction from a specific memory address X. Increment memory address X to the next instruction address
2. **decode** the instruction to determine what the instruction is
3. **execute **the instruction 

The CPU consists of various **_registers_** and an **_Arithmetic Logic Unit_** (**_ALU_**)[^1]. The CPU is connected to main memory via address, data, and control buses. Figure ISA-1 shows CPU, registers, ALU, main memory, and buses. Registers are like small, superfast main memory locations. For example, one register may hold 32-bits of information or 64-bits of information. A 32-bit architecture has 32-bit registers and a 64-bit architecture has 64-bit registers. CPU **_load_** **_instructions_** move data from memory into registers and CPU **_store_** **_instructions_** move data from registers into memory. CPU **_arithmetic and logic_** instructions manipulate information by routing registers through the ALU. The ALU performs elementary school arithmetic operations (add, subtract, multiply, divide), logical bit operations (bitwise versions of logical and, or, and xor), and shift operations. The results of arithmetic and logic operations are placed back into a register. A RISC CPU manipulates information using a three step sequence.

1. Load information from memory to CPU registers, 
2. Apply operations add, subtract, multiply, divide, and, or, xor, and shift by routing the values of CPU registers through the ALU and back into registers, 
3. Store information from CPU registers to memory. 

CPU **_compare instructions_** compare the contents of registers capturing the results in a status register. The compare results are retained in the status register until the next compare instruction. 

The CPU instructions are located sequentially in memory. For example, four 32-bit Charm instructions are located sequentially at memory addresses 0x200, 0x204, 0x208, and 0x20c. In the typical CPU fetch-decode-execute sequence, the CPU fetches an instruction at a specific address (e.g., 0x200) and then gets ready to fetch the next instruction located at address 0x204. CPU **_branch instructions_** alter where the CPU fetches the next instruction to execute. An **unconditional branch instruction** executes the instruction at the destination address of the branch. **_Conditional branch instructions_** examine conditions in the status register before branching. For example, a branch if the condition is equal. The conditions are set by CPU **compare instructions**. The following low-level pseudocode demonstrates some basic concepts of a CPU.

* Load the four-bytes of main memory at address 1000, 1001, 1002, and 1003 to register 1 - `ldr r1, 1000`. The integer variable `x` may be located at these four bytes. This loads `x` from memory into a register in the CPU.
* Load the four-bytes of main memory at address 2000, 2001, 2002, and 2003 to register 2 - `ldr r2, 2000`. The integer variable `y` may be located at these four bytes. This loads `y` from memory into a register in the CPU.
* Compare the contents of register 1 to register 2. Set the result of the compare in the CPU’s status register - for example, if register 2 is equal to register 3, set the compare result to be equal - `cmp r2, r3`. Given the first two bullets have occurred, this compares the variable `x` to the variable `y`.
* Route the contents of register 1 and register 2 through the ALU to add them and place the sum into register 3 - `add r3, r1, r2`. Given the first two bullets have occurred, this adds the variable `x` to the variable `y`, and places the sum into register 3.
* Store the four-bytes of register 3 to main memory addresses 3000, 3001, 3002, and 3003 - `store r3, 3000` Given the first four bullets have occurred and the variable `z` is located at these four bytes, this stores the sum of `x` and `y` into `z`.

A **program** _consists of algorithms and data structures_. Our C algorithms are built from sequential statements, conditional statements, and loops. The C algorithms are translated to low-level machine instructions by the C compiler and linker. **_Machine instructions_** are executed by the CPU. **_Machine instructions_** are defined by the ISA. Main memory consists of a sequential collection of bytes, where each has an address. The machine instructions that comprise a computer program are stored in the main memory. Each instruction is located at a specific address. **_Assembly code_** is a human-readable version of machine instructions. In Module ISA, we learn how to write assembly code that corresponds to several C code snippets. We examine small C programs, and create the corresponding assembly code. In essence, we use our brains to translate C code snippets into Charm assembly. We become a human C compiler. We use **chasm** to translate our assembly code to executable code, which we execute in **chemu** to test that our translations are correct.

The CPU has several specialized registers. Two specialized registers are the **_Program Counter_** (**_pc_**) (sometimes called the **_Instruction Pointer_** (**_ip_**)) and status register (**_cpsr_**). The pc contains the address of a machine instruction that the CPU executes. The status register keeps the result of comparison instructions - for example, two registers are equal, not equal, or less than. The results of comparison instructions are used by conditional branch instructions - for example, branch on not equal to a new address. A computer performs three **_stages_** of instruction execution in a continuous loop. The three stages **FETCH**, **DECODE**, **EXECUTE** are shown in Figure ISA-2.

[[images/cpuRegsAlu1.jpg|CPU, Regs, ALU, Buses, Memory]]

#### Figure ISA-1. CPU, Registers, ALU, Memory, and Buses

1. The Program Counter (pc) is a register in the CPU, and it contains the memory address of the instruction to be executed.
2. **Fetch** the instruction (pointed to by pc) and place it in the instruction register in the CPU.
3. Increment the pc to point to the next sequential instruction.  For the ISAs defined by Charm, ARM A32 and ARM A64, the pc is incremented by 4 since each instruction is 4-bytes long.
4. **Decode** the instruction. This step examines the instruction fetched into the instruction register, and determines what the instruction is. See next step for example instructions. 
5. **Execute** the instruction.  Example instructions**.**
    1. Load a register with the contents of some memory address.
    2. Store a register to some memory address.
    3. Add two registers and place the result in another register - these types of instructions route the registers through the ALU to accomplish the operation.
    4. Compare two registers - these type of instructions set the condition codes (e.g., equal, less than) in the status register.
    5. Branch (either unconditionally or conditionally) to a destination address - branch instructions place the destination address in the pc.
6. Goto to 1

#### Figure ISA-2. CPU’s Fetch, Decode, Execute Loop

## CPU, Memory, Buses, and State

A computer is a state machine. The contents of main memory and CPU registers represent the state. The state changes each time a CPU completes the fetch, decode, execute cycle for a machine instruction. Data and instructions, which are located in memory, are **_loaded_** (or **_fetched_**) into registers of the CPU, and data from registers of the CPU is **_stored_** into memory. Load and store are two assembly instructions. The CPU and memory exchange information using three **_buses_** (or **_data_** **_paths_**) - **_address_**, **_data_**, and **_control_**. The address, data, and control buses are used to move data between memory and the CPU. Each byte of memory has a unique address. To fetch (or load) a byte from memory into a CPU register, the CPU and memory perform the following sequence.

1. The CPU places the address of the byte on the address bus.
2. The CPU places a read request on the control bus. 
3. Memory places the contents of that byte on the data bus. 
4. The CPU places the byte on the data bus into the register. 

To store a byte from a CPU register into memory, the CPU and memory perform the following sequence.

1. The CPU places the contents of the byte on the data bus. 
2. The CPU places the address in which to store the byte on the address bus.
3. The CPU places a write request on the control bus. 
4. Memory stores the data on the data bus into the address on the address bus. 

Charm is a 32-bit ISA. Charms registers and addresses are 32-bits. The load and store instructions move 32-bits (4 bytes) from/to memory into/out of registers. The CPU has internal buses that connect registers to the ALU. Arithmetic and logic instructions cause the contents of registers to be routed through the ALU and back into registers. For example, an add instruction routes two registers through the ALU, which does the add, placing the sum into a register. Compare instructions route two registers through the ALU comparing their contents, setting the result in the CPU’s status register, called the `cpsr` in Charm. For example, comparing two registers that have the same value sets the Z bit in the `cpsr`, which indicates equality. Figure ISA-3 shows CPU (with registers and ALU), memory, and the address/data/control buses.

[[images/cpuRegsAlu2.jpg|CPU, Regs, ALU, Buses, Memory]]

#### Figure ISA-3. State Machine and Assembly Instructions


<!-- Footnotes themselves at the bottom. -->
## Notes

[^1]:
     CPU’s can also contain other elements such as cache, memory management units, and floating point units

