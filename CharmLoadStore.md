## Charm Load and Store Instructions

Load and store instructions are used to move information between memory and registers. The assignment statement in the Charm assembly shown in Figure ISA-4 and repeated here demonstrates load and store instructions. 

<span style="text-decoration:underline;">Assembly Code</span>			<span style="text-decoration:underline;">C Code</span>

```
ldr r0, #0x104 // b to r0	// a, b, c at addresses 0x100, 0x104, and 0x108
ldr r1, #0x108 // c to r1	int a, b = 20, c = 30;
add r2, r0, r1 // b+c to r2	a = b + c;
str r2, #0x100 // b+c to a
```
Charm registers are 32-bits or four bytes. The `ldr` (or load register) instruction moves four bytes of memory to a register, and the `str` (or store register) instruction moves the contents of a register to four bytes of memory. The `ldb` (or load register byte) instruction moves one byte of memory to a register bits 0 to 7, and the `stb` (or store register byte) instruction moves the bits 0 to 7 of a register to a byte of memory. `ldr`, `ldb`, `str`, and `stb` instructions have two operands - the destination register and the address. 

### Addressing Modes

The instructions can specify an address by (1) placing it directly in the instruction or (2) using a base register. For an address directly in an instruction, the 32-bit instructions have 8-bits for the opcode, 4-bits for the destination register, and 20-bits for a memory address of the operand. For example, to load the contents of memory locations `0x104`, `0x105`, `0x106`, and `0x107` into register 0, `ldr` `r0`, `0x104` has `0x10` as the opcode, `0x0` (or `r0`) as the destination register operand and `0x00104` as the address operand. The 32-bits representing this instruction are `0x10000104` (see Figure ISA-13). Embedding the address in an instruction is not something modern ISAs for ARM and Intell do because it limits the number of bits in the address. Modern computers have 8, 16, 32, and more gigabytes of main memory, which require 33, 34, and 35 address bits. The 20-bit address in a Charm load/store instruction can access 2<sup>20</sup> bytes (or one megabyte) of memory, which is plenty for learning how to write assembly code. The simplicity of including an address in an instruction helps when learning how to write assembly code. 

The load and store instructions can use a base register for the address operand. A base register points to the base address of the four bytes of memory. For example to load a register, `r0`, with the contents of memory locations `0x40`, `0x41`, `0x42`, and `0x43`, you place the base address `0x40` in a register, for example `r5`, and the instruction `ldr` `r0,[r5]`, loads `r0` with the contents of memory locations `0x40`, `0x41`, `0x42`, and `0x43`. Similarly `str` r`0,[r5]` stores the contents of `r0` to memory locations `0x40`, `0x41`, `0x42`, and `0x43`. There are several options when using base register addressing modes.

* Immediate Offset - `ldr` `r0,[r5, #4]`, adds 4 to the value in `r5` to create the address. The immediate offset is a 16-bit twos-complement value.
* Register Offset - `ldr` `r0,[r5, r6]`, adds `r6` to `r5` to create the address
* Register Offset Shift - `ldr` `r0,[r5, r6, 2]`, shifts the value in `r6` two bits left and then adds the result to `r5` to create the address
* Pre Increment Immediate - `ldr` `r0,[r5, #4]!`, adds 4 to the value in `r5`, updates `r5` to this sum, uses r5 to create the address.
* Pre Increment Register - `ldr` `r0,[r5, r6]!`, adds `r6` to `r5` , updates `r5` to this sum, uses `r5` to create the address
* Post Increment Immediate - `ldr` `r0,[r5], #4`, uses `r5` to create the address, adds 4 to the value in `r5`, updates `r5` to this sum.
* Post Increment Register - `ldr` `r0,[r5], r6`, uses `r5` to create the address, adds `r6` to the value in `r5`, updates `r5` to this sum.

The immediate offset address mode can be used with register `r15` to create PC relative addressing. For example, if the PC contains the value `0x210`, the instruction

`ldr` `r0, [r15, -16]` 

Loads the contents of memory locations `0x200`, `0x201`, `0x202`, and `0x203` into `r0`. PC relative loads and stores allows code to be relocated in memory without re-assembling. If the variable `a` is defined, the Charm assembler, `chasm`, generates PC relative loads/stores for the following style of programming: `ldr` `r5,` `!a`

### Base Register Good Uses

The use of base registers are required to create a function stack and for Charm to access more than a megabyte of memory. Base registers are also nice for iterating through arrays - simply put the address of an array in a register and access array elements as offsets with post increment. Code samples processing arrays are provided assembly loop programming. 

Register 13 (`r13` or `sp`) is designated the stack pointer. A function stack is allocated by the function entry sequence (see Section **Assembly Programming Stacks**) by subtracting the number of bytes required for the function from the `sp`. All of the function’s local variables are on the stack, and they are referenced as offsets from `r13`. 

A 32-bit address accesses four gigabytes of memory. For example, the instruction, `ldr` `r0,#0xfffffff0`, cannot fit into a 32-bit instruction because the address is 32-bits and you need room in the instruction for the `ldr` opcode on the destination register. The use of a base register solves this problem. When using a base register as an addressing mode, instruction formats allow adding and subtracting values from the base address to create the memory address that is accessed. The Charm programs we write are small. We do not need to access 4GB of memory; however, we do need base registers for iterating through arrays and creating function stacks.

### Counting Memory Accesses

When the CPU executes `ldr/str` instructions, the CPU must access memory two times. The first memory access fetches the instruction from memory. The second access fetches/stores information from/to memory to/from the register. 

### Load and Store Instruction Formats

Figure ISA-6 shows Charm load and store instructions and their addressing modes.

```
    opcd: instruction		instruction semantics

```
* <code>0x1?: ldr rd, <em>mem</em></code> 		loads word from <em>mem</em> into <code>rd</code>
* <code>0x2?: ldb rd, <em>mem</em></code> 		loads byte from <em>mem</em> into <code>rd</code>
* <code>0x3?: str rd, <em>mem</em></code> 		stores word from <code>rd</code> to <em>mem</em>
* <code>0x4?: stb rd, <em>mem</em></code> 		stores byte from <code>rd</code> to <em>mem</em>

<em>mem</em>: memory address formats

```
    opcd: address mode		address semantics

```

* <code>0x?0: <em>addr<sub>20</sub>_			`Memory address - 20-bit unsigned number _addr<sub>20</sub>_ 
* `0x?1: `[`rm`] 			Memory address in `rm`			
* `0x?2: `[`rm`, #_imm<sub>16</sub>_] 		Memory address in `rm` offset by 16-bit 2’s comp number #_imm<sub>16</sub>_	
* `0x?3: `[`rm`, `rn`] 		Memory address in `rm` offset by variable bytes in `rn`		
* `0x?4: `[`rm`, #_imm<sub>16</sub>_]`!`  		Update `rm` by 16-bit 2’s comp num #_imm<sub>16</sub>_, access memory  \
				address in `rm`
* `0x?5: `[`rm`, `rn`]`!`  		Update `rm` by `rn` bytes, access memory address in `rm`
* `0x?6: `[`rm`], #_imm<sub>16</sub>_ 		Access memory address in `rm`, update <code>rm<em> </em></code>by 16-bit 2’s comp num  \
				#<em>imm<sub>16</sub>_
* `0x?7: `[`rm`], `rn` 		Access memory address in `rm`, update `rm` by `rn`
* `0x?8: `[`rm`, `rn,` #_imm<sub>12</sub>_] 	Memory address in `rm` offset by variable bytes in `rn`, which is  \
				shifted left or right by #_imm<sub>12</sub>_ before adding to `rm`.	Positive shifts  \
				left and negative shifts right.


#### Figure ISA-6. Charm Load and Store Instructions


### Sample Charm Assembly and C Equivalent

Figure ISA-7 shows several Charm `ldr/str` instructions and their C equivalent. You should notice how a base register in Charm contains an address, which is equivalent to a pointer in C. Charm’s pre and post increment formats translate directly to C’s pre and post increment operators. This close connection between C and assembly was a goal of Kernighan and Ritchie when they designed the C language - a high-level language that allows access to low-level features.

Charm Assembly					C Equivalent


```
registers r0, r5					int r0, *r5;
ldr r0,[r5]						r0 = *r5;
str r0,[r5]						*r5 = r0;
ldr r0,[r5,#4]					r0 = r5[1]; or r0 = *(r5+1);
ldr r0,[r5,#4]!					r0 = *(++r5) // pre-index
ldr r0,[r5],#4					r0 = *(r5++) // post-index
```

#### Figure ISA-7. Charm Load and Store Instructions and C Equivalent

