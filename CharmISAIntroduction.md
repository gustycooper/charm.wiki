# Charm ISA - Introduction

The **_Instruction_** **_Set_** **_Architecture_** (**_ISA_**) defines the workings of a CPU. The ISA defines how software communicates with the hardware. High-level languages such as C, C++, Java, JavaScript, etc. do not execute on the CPU. High-level languages must be translated into the CPU’s ISA in order to execute on the CPU. Today, there are two main ISA’s - Intel and ARM. We study the Charm ISA, which is based upon the ARM A32 ISA. Charm is simplified and designed to be a teaching ISA. Charm is a 32-bit ISA, all instructions are 32-bits, and it has a 32-bit address space. Approximately 95% of all CPUs made are ARM. ARM CPUs are used in all smart phones. Intel and AMD CPUs are used in laptops, desktops, and servers. Apple has transitioned to ARM-based laptops and desktops. ARM terminology for their chips, cores, and assembly language can be confusing. ARMV7 and ARMV8 are the most recent ARM architectures. ARMV7 executes A32 ISA, and ARMV8 executes A32 and A64 ISA. Both A32 and A64 define instructions to be 32-bits; however, the layout of bits in the instructions are different. For example, the binary of an A32 load instruction is different from an A64 load instruction. A32 defines 32-bit registers and a 32-bit address space. A64 defines 64-bit registers and a 64-bit address space. Assembly programming in A32 and A64 is similar. The more modern ARM processors, such as the Apple A14 and M2 chips are ARM A64. Charm is similar to ARM A32. The skills you develop learning to solve problems in Charm assembly language are easily transferred to any ISA and assembly language.

## C Assignment Statement in Assembly Code 

Figure ISA-4 shows C code and Charm assembly code. The program’s data and code are located in memory. The `int` variables `a`, `b`, and `c` are located at memory addresses `0x100`, `0x104`, and `0x108`. Each variable occupies 4 bytes (or 32-bits). For example, the variable `a` is located in bytes `0x100`, `0x101`, `0x102`, and `0x103`. In this case, memory addresses from `0x100` to `0x1ff` are the static section of the program. The Charm assembly instructions are located at memory addresses `0x200`, `0x204`, `0x208`, and `0x20C`. In this case, memory addresses from `0x200` to `0x2ff` are the code section of the program. Each instruction is 4 bytes (or 32-bits). The `ldr` `r0`, #`0x104` loads the 4 bytes from memory addresses `0x104`, `0x105`, `0x106`, and `0x107` into register `r0`. These are the memory locations of the variable `b`, which means `ldr` `r0`, #`0x104` loads the variable `b` into `r0`. We can read the assembly instruction captured by the mnemonic `ldr` `r1`, #`0x104`. In memory this specific `ldr` instruction is stored as the 32-bit number `0x10000104`. After executing this `ldr` instruction, `r0` contains `20`, because memory locations `0x104` through `0x107` contain `20`. The `ldr` `r1`, #`0x108` loads the variable `c` into register `r1`.  After executing this `ldr` instruction, `r1` contains `30`.  The `add` `r2,r1,r0` instruction adds `r0` to `r1` and puts the sum in `r2`. After this instruction, `r2` contains `50`. The `str` `r2`, #`0x100` stores the contents of `r2` in the variable `a`. After this instruction, the memory locations `0x100`, `0x101`, `0x102`, and `0x103` (which is where `a` is) contains `50`. Figure ISA-4 shows the four instructions located at memory addresses `0x200`, `0x204`, `0x208`, and `0x20C`. Each instruction occupies 4 bytes. For example, the instruction `ldr` `r0,` `#0x100` is located in bytes `0x200`, `0x201`, `0x202`, and `0x203`. When the `PC` has `0x200`, the CPU performs fetch, decode, execute for `ldr` `r0,` `#0x100`. The values in the PC are `0x200`, `0x204`, `0x208`, and `0x20C` as this assignment statement is executed.

[[images/cpuMemAssembly.jpg|CPU, Memory, Assembly]]

#### Figure ISA-4. C Code and Assembly Code

## Introduction to Charm Assembly Programming

The code shown in Figure ISA-4 is Charm assembly code; however, the Charm assembler provides ways for you program using labels for the identifiers a, b, and c. This means that instead of programming `ldr` `r1`, #`0x108`, you can write `ldr` `r1`, `c`. The following is the Charm assembly code corresponding to Figure ISA-4. The line numbers in red font are included for discussion.

```
01 .data 0x100
02 .label a
03 0  // int a = 0;
04 .label b
05 20 // int b = 20;
06 .label c
07 30 // int c = 30;
08 .text 0x200
09 // a = b + c;
10 .label code
11 ldr r0, b      // put b in r0
12 ldr r1, c      // put c in r1
13 add r2, r0, r1 // r0 + r1 in r2
14 str r2, a      // put r2 in c
```

The `.data 0x100` directive on line 01 defines the static data portion of the program to begin at address 0x100. Lines 03, 05, and 07 place three 32-bit numbers in the static data portion. The number 0 is at addresses 0x100, 0x101, 0x102, and 0x103; the number 20 is at addresses 0x104, 0x105, 0x106, and 0x107, and the number 30 is at addresses 0x108, 0x109, 0x10a, and 0x10b. The `.label` directives on lines 02, 04, and 06 define identifiers that can be used on Charm instructions. The Charm assembler assigns an address to an identifier on a `.label` directive. For example, the `ldr r0, b` instruction on line 11 references the identifier `b`, which the Charm assembler translates to `0x108`, which is the address assigned to the identifier `b`. The `.text 0x200` directive on line 08 defines the code portion of the program to begin at address 0x200. The four Charm instructions (each are 32-bits) on lines 11 through 14 are located at memory addresses `0x200`, `0x204`, `0x208`, and `0x20c`. Compilers and assemblers historically use the term text to be code. Charm and `chasm` follow this style.

In our C programming, we learned that programs have four sections: code, static data, heap data, and stack data. This brief introduction has shown how to create code and static data using Charm and `chasm`. In section **Assembly Programming** - Stacks we learn how to create the stack data portion.

## Charm Registers

Charm has 16 general purpose registers, `r0` through `r15`.  Each register is 32-bits. Registers can hold integers, floating point numbers, and addresses. Registers can be used as operands on instructions. Several registers have special meanings. Figure ISA-4 shows the 16 registers. The registers with special meanings are the following.

* `r13` - Stack Pointer (`sp`) - `r13` is the stack pointer and referred to as either `r13` or `sp`. The `sp` is used for stacks on function calls.
* `r14` - Link Register (`lr`) - `r14` is the link register and referred to as either `r14` or `lr`. The `lr` is used by the `blr` instruction, which branches to a destination address and stores the return address in `r14`.
* `r15` - Program Counter (`pc`). - `r15` is the program counter and referred to as either `r15` or `pc`. The address in the `pc` is used to implement the fetch, decode, and execute cycle.

Charm also provides 16 registers that are used by the operating system in kernel and interrupt mode. These registers are described in the Section Charm Operating Systems (FIX LINK).

## Charm Status Register

Charm has one 32-bit status register (`cpsr`), which is defined as follows. Figure 4 shows the CPSR. The `N` and `Z` bits are used to implement conditional branches.

* `N` - bit 31 - Negative flag which is set when the operation is negative; otherwise cleared
* `Z` - bit 30 - Zero flag, which is set when the operation is zero; otherwise cleared
* `C` - bit 29 - Carry flag, which is set when the result of an unsigned operation creates an overflow; otherwise cleared. For example, when adding two 32-bit quantities creates an answer that does not fit into 32 bits, the `C` flag is set. This bit can be used to implement 64-bit unsigned arithmetic with 32-bit registers. For now in Chemu, the C flag will always be 0.
* `V` - bit 28 - Overflow flag, which is set when signed arithmetic causes an overflow; otherwise cleared. If addition and a Positive+Positive yields Negative or Negative+Negative yields a Positive, the `V` flag is set. If subtraction and a Negative-Positive yields a Positive or Positive-Negative yields a Negative, the `V` flag is set. For now in Chemu, the C flag will always be 0.
* `U` - bit 27 - User mode flag, which is set when the CPU is in user mode. The `U` bit is reset when the CPU is in kernel mode. The `ker` instruction changes the CPU mode from user to kernel mode. A timer interrupt changes the CPU mode from user to interrupt mode.
* `K` - bit 26 - Kernel mode flag, which is set when the CPU is in kernel mode. The K bit is reset when the CPU is in kernel mode. The `ker` instruction changes the CPU mode from user to kernel mode.
* `I` - bit 25 - Interrupt mode flag, which is set when the CPU is in interrupt mode. The I bit is reset when the CPU is not in interrupt mode. A timer interrupt changes the CPU mode from user to interrupt mode.
* Previous mode - bits 20 to 23 - Indicates the previous mode, which 0 indicates the previous mode was user, 1 indicates the previous mode was kernel, and 2 indicates the previous mode was interrupt mode.
* `OS` - bit 1 - OS loaded flag, which is set when Chemu is invoked with the `-o` or `-m` options to load one of the Charm operating systems.

## Charm Modes of Execution

Charm defines two modes of execution - user and operating system (or OS). User mode is where regular user applications execute. OS mode is where the OS executes. OS mode has two modes - kernel and interrupt. The `ker` instruction generates a synchronous interrupt which transitions Chemu from user mode to kernel mode. The timer interrupt is an asynchronous interrupt which transitions Chemu to interrupt mode. Both synchronous and asynchronous Interrupts are handled by the interrupt vector table, which (currently) is defined to be at memory location `0xff00`. `cpu.c` has a function `set_rupt` that is called from `command.c` to establish the base address of the interrupt vector table to be 0xff00. Interrupt vectors are processed differently by the basic OS (`os.s`) and the process OS (`chaos.s`). See the Section Charm Operating Systems (FIX LINK) for how each OS processes interrupts.

Several Charm instructions are mode dependent. The mode of execution is shown in the `U`, `K`, and `I`` bits of the Charm status register. The `ker` instruction is only available when in user mode. The `srg`, `ioi`, `mkd`, and `mks` instructions are only available when in OS mode. Executing a mode dependent instruction in the incorrect mode results in an illegal instruction. 

When you load a program in Chemu, it begins in user mode, with the `U` bit set. The `ker` instruction is used to transition from user mode to kernel mode. When performing the `ker` instruction, Chemu clears the `U` bit in the status register, generates a user-to-kernel mode interrupt, which is handled by the interrupt vector table to enter the base address of the OS. The simple OS (os) transitions back to user mode using the srg instruction to set the U bit in the status register. See Section chaos.s (FIX LINK) for how chaos processes interrupts.

## CPU Pipeline

This section briefly introduces the term pipeline because Chemu has a pipeline command, which requires a tiny understanding of the pipeline concept. We cover pipelines in more detail in our next module. Recall that instructions have three stages: fetch, decode, and execute. CPUs peform instruction level parallelism by executing instruction stages concurrently, which is referred to as a pipeline. Instruction level parallelism is one technique that has improved the throughput of modern CPUs. Figure ISA-5 shows instruction stages placed in a **_pipeline_** of concurrently executing stages. The numbered bar across the top shows the clock pulse of the CPU. A 1Ghz CPU has a tiny clock pulse that is 1 second divided by a billion. As shown in Figure ISA-5, executing 3 instructions end to end takes 9 clock pulses. Creating a pipeline allows the CPU to overlap the stages. For example, the CPU performs the fetch of subsequent instruction at the same time as the decode of the current instruction. A three stage pipeline allows the CPU to complete 8 instructions in 9 clock pulses. A pipeline is similar to a pizza oven with a conveyor belt that can hold 9 pizzas. If it takes 9 minutes to cook one pizza on the conveyor belt, you can cook 9 pizzas in 18 minutes if you keep the conveyor belt loaded. Pipelines have hazards, which are covered in our next module.

[[images/instructionPipeline.jpg|Instruction Pipeline]]

#### Figure ISA-5. CPU Pipeline

## Big and Little Endian

Memory is a sequence of bytes (8-bit quantities), where each byte has an address. Data and instructions are moved to/from memory bytes. Registers are multiple bytes. Charm registers are 32-bits, which is four bytes. ARM A64 has 64-bit registers. This means multiple bytes are moved into and out of registers. The CPU ISA defines how to place four consecutive bytes into 32-bit registers. **_Big_** **_Endian_** places the lowest addressed memory byte into the upper 8-bits of the register. **_Little Endian_** places the lowest addressed memory byte into the lower 8-bits of a register. The following diagram demonstrated Big and Little Endian.

[[images/bigLittleEndian.jpg|Instruction Pipeline]]

Most computers today are Little Endian. ARM processors have the ability to be either Big or Little Endian, but most systems use the Little Endian mode. The network byte order is Big Endian. Charm is Big Endian. 

## Homework

Use paper and pencil to complete the following.

1. Install chasm and chemu on your computer.
2. Draw Figure ISA-4 and walk through the assembly code to achieve understanding.
3. Write our definition of a computer.
4. What is an ALU?
5. What is a CPSR?
6. Describe the address, data, and control buses.
7. Describe the Fetch-Decode-Execute cycle.
8. What is a pipeline?
9. What is ISA?
10. What are the registers in ARM A32 ISA?
11. How many bytes is each instruction in ARM A32 ISA?
12. What is the maximum number of bytes of memory ARM A32 ISA supports?
13. What are Big and Little Endian?
