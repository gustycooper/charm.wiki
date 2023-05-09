## Charm Instruction Formats

Charm ISA has three instruction formats, which are in Figure ISA-13. The goal of the instruction format is simplicity. I suppose that one must do other things to accommodate the low-level logic of a real CPU; however, these formats somewhat easily allowed me to create an assembler (Chasm) and a computer emulation (Chemu). Chasm translates the assembly code into 32-bit hex numbers that are one of the three instruction formats. Chemu loads the 32-bit hex numbers into memory and allows users to execute the programs.

See the Charm Reference card for a concise listing of Charm instructions, including the format of each.

[[images/charmInstFormat.png|Charm Instruction Formats]]

#### Figure ISA-13. Charm Instruction Formats

* F1 - Used for the following sample instructions.
    * `add rd, rm, rn`
    * `ldr rd, [rm, rn]`
    * `ldr rd, [rm], rn`
    * `mov rd, rm`
* F1A - Used for the following sample instruction.
    * `ldr rd, [rm, rn, 2]`
* F2 - Used for the following sample instructions.
    * `ldr rd, address // address is a 20-bit unsigned number`
    * `bal address     // address is a 20-bit unsigned number`
    * `bal !address    // address is a 20-bit 2's complement number`
    * `mov rd, #imm    // imm is a 20-bit 2's complement number`
    * `mva rd, address // address is a 20-bit unsigned number`
* F3 - Used for the following sample instructions.
    * `ldr rd, [rm, #imm] // imm is a 16-bit 2's complement number`
    * `ldr rd, [rm], #imm // imm is a 16-bit 2's complement number`
    * `ldr rd, [rm]       // imm field is 0`
    * `add rd, rm, #imm   // imm is a 16-bit 2's complement number`
