## Introduction

We write Charm assembly programs. To assemble, load, and execute our assembly programs,  we use a pair of tools. 

* `chasm` is a Charm assembler.
* `chemu` is a Charm emulator.

The section **Installing Charm Tools** describes how to install and use `chasm` and `chemu`. This section is the Charm, `chasm`, and `chemu` user guide.

Charm assembly instruction categories are load and store instructions, move instructions, arithmetic and logic instructions, compare instructions, and branch instructions.

Charm arithmetic operations support 32-bit integers and 32-bit floating point numbers. The floating point format is IEEE 754 32-bit.

## Charm Reference Card

The file charmCardLandscape provides a concise listing of all Charm instructions. You can use it when creating Charm assembly programs.

## Charm Instructions

All Charm instructions are 32-bits. The section **Charm Instruction Formats** shows how the 32-bits are allocated. These 32-bits are the binary version of the instruction. You create the assembly version of the instruction and `chasm` translates the assembly into the binary. For example, the assembly instruction `mov` `r3`, `#4` is translated to `0x70300004`. Each Charm instruction has an 8-bit opcode that is in bits 24-31 (see Figure ISA-13). The sections describing Charm instructions have a table that shows the opcode, the instruction, and the instruction semantics. On your first reading of the material, just focus on the instruction and instruction semantics, and this is the knowledge needed for assembly programming. The opcode is needed to understand the information in the section Charm Instruction Format. The following are sample instruction descriptions. 

```
    opcd: instruction		instruction semantics

```

* `0x50: add rd, rm, rn	rd ← rm + rn		add`
* `0x?0: mov rd, op2		rd ← op2  op2 is two's complement`

```
op2 can be 
    opcd: op2 value		op2 semantics

```

* `0x7?: rm 			`Value in register `rm`
* <code>0x8?: <em>imm<sub>20</sub>_ 			`20-bit 2’s complement number in _imm<sub>20</sub>_

The `instruction` column shows an instruction and its operands. The operands are shown as generic values. For example, the generic values `rd`, `rm`, `rn` are replaced with real register values: `add` `r3,` `r2,` `r0`.

The `instruction semantics` column describes what the instruction does. For example,  \
`rd ← rm + rn `means that the values of `rm` and `rn` are added together with the sum placed into `rd`. The sample instruction `add` `r3,` `r2,` `r0` adds `r2` and `r0` with the sum placed in `r3`.

The `opcd` column can be used to construct the 8-bit instruction opcode, which is shown in Figure ISA-13. For the `add` instruction, the `0x50` is its opcode. For the `mov` instruction, the `0x?0` is the bottom four bits of the opcode. The upper four bits are dependent upon `op2`, which can be a register (e.g., `mov` `r0,` `r5`) or an immediate (e.g., `mov` `r0,` `#4`). The upper four bits are `0x6?` if `op2` is a register and `0x7?` if `op2` is an immediate value. The opcode is constructed by a bitwise or of the two values. Continuing this example, the opcode `0x60` is for a `mov` instruction with a register as `op2`, e.g., `mov` `r0`, `r4.` The opcode `0x70` is for a `mov` instruction with an immediate as `op2`, e.g., `mov` `r0,` `#4`

## Charm Registers

Charm has 16 general purpose registers, `r0` through `r15`.  Each register is 32-bits. Registers can hold integers, floating point numbers, and addresses. Registers can be used as operands on instructions. Several registers have special meanings. Figure ISA-4 shows the 16 registers. The registers with special meanings are the following.

* `r13` - Stack Pointer (`sp`) - `r13` is the stack pointer and referred to as either `r13` or `sp`. The `sp` is used for stacks on function calls.
* `r14` - Link Register (`lr`) - `r14` is the link register and referred to as either `r14` or `lr`. The `lr` is used by the `blr` instruction, which branches to a destination address and stores the return address in `r14`.
* `r15` - Program Counter (`pc`). - `r15` is the program counter and referred to as either `r15` or `pc`. The address in the `pc` is the location of the instruction to be executed, and it is used to implement the fetch, decode, and execute cycle.

## Charm Status Register

Charm has one 32-bit status register (`cpsr`), which is defined as follows. The `N` and `Z` bits are used to implement conditional branches.

* `N` - bit 31 - Negative flag which is set when the operation is negative; otherwise cleared
* `Z` - bit 30 - Zero flag, which is set when the operation is zero; otherwise cleared
* `C` - bit 29 - Carry flag, which is set when the result of an unsigned operation creates an overflow; otherwise cleared. For example, when adding two 32-bit quantities creates an answer that does not fit into 32 bits, the `C` flag is set. This bit can be used to implement 64-bit arithmetic with 32-bit registers.
* `V` - bit 28 - Overflow flag, which is set when signed arithmetic causes an overflow; otherwise cleared. If addition and a Positive+Positive yields Negative or Negative+Negative yields a Positive, the `V` flag is set. If subtraction and a Negative-Positive yields a Positive or Positive-Negative yields a Negative, the `V` flag is set.
* `U` - bit 27 - User mode flag, which is set when the CPU is in user mode. The `U` bit is reset when the CPU is in kernel mode. The `ker` instruction changes the CPU mode from user to kernel.
* `OS` - bit 1 - OS loaded flag, which is set when Chemu is invoked with the `-o` option to load the Charm operating system.

## Charm Instruction Keywords

Charm instruction keywords are the following. The instructions are explained in subsequent sections.

```
    ldr, ldb, str, stb, add, sub, mul, div, mod, and, orr, eor, 
    adc, sbc, adf, suf, muf, dif, mov, mva, cmp, tst, teq, shf, 
    sha, rot, one, fti, itf, cmf, bal, beq, bne, blt, ble, bgt, 
    bge, blr, ker, srg, ioi, adi, sbi
```

**NOTE**: `adi` and `sbi` are temporarily retained for legacy code. Use the regular arithmetic instructions with `op2` as an immediate, e.g., `add r0, r1, 7`.

## Interpreting Registers in Charm Instructions

Instruction descriptions use notations `rd`, `rm`, and `rn` as registers. For example, the `add` instruction is described as `add` `rd`, `rm`, `rn`. 

* `rd`, `rm`, and `rn` are any of Charm’s 15 registers and they are denoted `r0`, `r1`, …, `r15`.
* `rd` - is the destination register. For most instructions, `rd` receives the results of the instruction. For example, `add` `r0,` `r1,` `r2` places `r1+r2` into `r0`. For store instructions `rd` is the source register. It contains the data that is stored into memory.
* `rm` - is the second register used by the instruction, if the instruction has two registers.
* `rn` - is the third register used by the instruction, if the instruction has three registers.
* The letters `d`, `m` and `n` in `rd`, `rm`, and `rn` are like math variables that can be numbers 0 through 15 to create `r0`, `r1`, …, `r15`. Just remember the alphabet order - `l` `m` `n` `o` `p` - to remember the order of `rm` and `rn`.
