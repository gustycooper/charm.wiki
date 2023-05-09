## Charm Assembly Homework

1. What are the Charm registers?
2. What are the values in the Charm status register?
3. What are the five categories of Charm instructions?
4. What are the Charm instructions that move data from / to memory to / from registers?
5. A computer is a machine that stores and manipulates information under the control of a changeable program. What are the Charm instructions that manipulate information, where manipulate means to combine values to create a new value?
6. Under sequential execution of fetch-decode-execute, the address in the `pc` increments by 4. For example, the instruction at address 0x100 is executed, then the instruction at address 0x104, then the instruction at address 0x108, and so on. Which Charm instructions change the pc and disrupt this sequential execution?
7. What are conditional branch instructions and what are they used for?
8. What register do conditional branch instructions examine to determine if they must branch?
9. What are the two modes of execution in Charm and what are they used for?
10. Write the hex equivalent for the following Charm assembly instructions. To do this you have to use the Charm instruction formats and the Charm opcodes. Each hex value has 8 hex digits, which creates a 32-bit instruction.
    1. `add r0, r1, r2`
    2. `ldr r2, [r4, r5]`
    3. `ldr r1, [r2], r2`
    4. `mov r0, r1`
    5. `ldr r4, 0x100   // address is a 20-bit unsigned number`
    6. `bal 0x204       // address is a 20-bit unsigned number`
    7. `mov rd, #10     // imm is a 20-bit 2's complement number`
    8. `mva rd, x0204   // address is a 20-bit unsigned number`
    9. `ldr r2, [r13, #4] // imm is a 16-bit 2's complement number`
    10. `ldr r1, [r13], #8 // imm is a 16-bit 2's complement number`
    11. `ldr r0, [r1]     // imm field is 0`
    12. `add r4, r5, #1   // imm is a 16-bit 2's complement number`
