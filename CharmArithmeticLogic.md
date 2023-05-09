## Charm Arithmetic and Logic Instructions

Arithmetic and logic instruction perform operations add, subtract, multiply, divide, modulo, bitwise and, bitwise or, and bitwise exclusive or. Arithmetic and logic instructions have three operands - the destination register (`rd`), one source register (`rm`), and a second source which is either a register (`rn`) or a 16-bit immediate value (_imm<sub>16</sub>_). Charm uses the IEEE 754 32-bit floating point format, which is the same format used by C variables of type `float`. Figure ISA-9 shows the Charm arithmetic and logic instructions.

### Arithmetic and Logic Instruction Formats

```
    opcd: instruction		instruction semantics

```

* `0x?0: add rd, rm, op2	rd ← rm + op2	add`
* `0x?1: sub rd, rm, op2	rd ← rm - op2	subtract`
* `0x?2: mul rd, rm, op2	rd ← rm * op2	multiply`
* `0x?3: div rd, rm, op2	rd ← rm / op2	divide`
* `0x?4: mod rd, rm, op2	rd ← rm % op2	modulo`
* `0x?5: and rd, rm, op2	rd ← rm & op2	bitwise and`
* `0x?6: orr rd, rm, op2	rd ← rm | op2	bitwise or`
* `0x?7: eor rd, rn, op2	rd ← rn ^ op2	bitwise exclusive or`
* `0x?8: adc rd, rm, op2	rd ← rm + op2	add with carry`
* `0x?9: sbc rd, rm, op2	rd ← rm - op2	sub with carry`
* `0x?a: adf rd, rm, op2	rd ← rm + op2	add floating point`
* `0x?b: suf rd, rm, op2	rd ← rm - op2	sub floating point`
* `0x?c: muf rd, rm, op2	rd ← rm * op2	mul floating point`
* `0x?d: dif rd, rm, op2	rd ← rm / op2	div floating point`

    ```
    op2 can be 
    ```

* `opcd: op2 value		op2 semantics`
* `0x5?: rm 			`Value in register `rm`
* <code>0x6?: <em>imm<sub>16</sub>_ 			`16-bit immediate _imm<sub>16</sub>_ value in instruction

#### Figure ISA-9. Charm Arithmetic and Logic Instructions
