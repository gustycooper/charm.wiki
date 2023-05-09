## Charm Move, Shift, Compare, and Convert Instructions

Move, shift, compare, and convert instructions manipulate information in registers of the CPU. They do not access information in memory. Load and store instructions are used to access information in memory. Figure ISA-8 shows Charm move, shift, compare, and convert instructions. Charm move, shift, compare, and convert instructions have two operands.

### Move Instructions

`mov` instructions do not create new information from existing information. `mov` instructions simply move information from one register to another or move a immediate value contained in the instruction to a register. For example `mov` `r3,` `r7` moves the contents of register 7 to register 3, and `mov` `r5,` `10` moves the immediate value 10 to register 5.

### Shift Instructions

Shift instructions (`shf`, `sha`, `rot`) create new information from existing information by shifting the contents of a register either to the left or to the right. A Charm shift instruction is like C’s `<&lt;` and `>>` operators. Shifting a register N bits to the left is the same as multiplying the value in the register by 2<sup>N</sup>. Shifting a register N bits to the right is the same as performing an integer divide by 2<sup>N</sup>. There are two shift instructions and a rotate instruction. The instructions have two operands - a register to shift and a shift count. A negative shift count shifts right and a positive shift count shifts left. A logical shift propagates zeros. For example, if register 7 contains a -1 (`0xffffffff` ), a `shf` `r7,` `-4` results in `0x0fffffff` in `r7` and a `shf` `r7,` `4` results in `0xfffffff0` in `r7`. An arithmetic shift propagates the most significant bit when shifting right and the least significant bit when shifting left. For example, if register 7 contains `0xffff0000`, a `sha` `r7,` `-4` results in `0xfffff000` in r7. For example if register 7 contains 1, a `sha` `r7,` `4` results in `0x1f` in `r7`. A rotate instruction circles the bits of a register. For example, if register 7 contains `0xf000ffff`, `rot` `r7,` -`4` results in `0xff000fff` in `r7`. And a `rot` `r7,` `4` results in `0x000fffff` in `r7`

Shift instructions could have been included with arithmetic and logic instructions, but they are grouped here because they have two operands.

### Compare Instructions

Compare instructions (`cmp`, `tst`, `teq`, `cmf`) compare the contents of two registers or compare the contents of one register to an immediate value contained in the instruction. The result of the compare instruction is stored in the status register (`cpsr`). Logically, a compare instruction remembers equal, not equal, greater than, greater than or equal, less than, and less than or equal. These logical values are captured in two bits of the `cpsr`: Z and N. See section **Charm Status** register for a discussion on these two bits. The results of compare instructions are used by the conditional branch instructions. The results of a compare instruction are retained in the `cpsr` until the next compare instruction.

### Convert Instructions

Convert instructions (`one`, `fti`, `itf`) convert the value of a register to a new value - convert an integer to a floating point, convert a floating point to an integer, and create a one’s complement of an integer. Move, shift, compare, and convert instructions have two operands - the destination register and either the source register or the source literal. 

### Counting Memory Accesses

Executing Charm move, shift, compare, and convert instructions requires the CPU to access memory one time. The single memory access fetches the instruction from memory. All of the information needed to execute the instruction is in the CPU - either a register or embedded in the 32-bits of the instruction. Notice there is no instruction to negate (or the 2’s complement) an operand. You have several options. You can put the one’s complement in a register and add 1 or you can subtract the value from 0.

### Mov, Shift, Compare, and Convert Instruction Formats

```
    opcd: instruction		instruction semantics

```

* `0x?0: mov rd, op2		rd ← op2  op2 is two's complement`
* `0x?1: mva rd, op2		rd ← op2  mov address; op2 is a positive number`
* `0x?2: cmp rd, op2		set flags for rd − op2`
* `0x?3: tst rd, op2		set flags for rd & op2`
* `0x?4: teq rd, op2		set flags for rd ^ op2`
* `0x?5: shf rd, op2		shift rd logical by op2. `

                ```
                op2>0 shifts left, op2<0 shifts right
                op2%32 is used as shift value
                ```

* `0x?6: sha rd, op2		shift rd arithmetic by op2%32 \
				op2>0 shifts left, op2&lt;0 shifts right`

```
					Left shift propagates bit 0, right shift bit 31

```

* `0x?7: rot rd, op2		rotate rd by op2%32`

                ```
                op2>0 rotates left, op2<0 rotates right
                ```

* `0x?8: one rd, op2		One's complement of op2 placed in rd.`
* `0x?9: fti rd, op2		Convert floating point op2 to integer in rd.`
* `0x?a: itf rd, op2		Convert integer op2 to floating point in rd.`
* `0x?b: cmf rd, op2		Compare floating point values.`


```
   op2 can be 
    opcd: op2 value		op2 semantics

```

* `0x7?: rm 			`Value in register `rm`
* <code>0x8?: <em>imm<sub>20</sub>_ 			`20-bit 2’s complement number in _imm<sub>20</sub>_ except for `mva`

#### Figure ISA-8. Charm Move, Compare, and Shift Instructions

