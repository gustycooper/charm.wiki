## Branch Instructions

Chemu’s CPU fetch, decode, execute cycle increments the `pc` (`r15`) by 4 on each iteration - fetch instruction at address `0x100`, fetch instruction at address `0x104`, fetch instruction at address `0x108`, and so on. Branch instructions place a new address in the `pc`. Branch instructions alter the sequential flow of control of a program. Programs have three primary forms of flow of control - sequential flow (one statement after another), conditional flow (an `if` or `switch` statement), and loops (`while`, `do` `while`, `for`). Branch instructions are used to create conditionals and loops. The labs **ISA If Statements** and **ISA Loops** allow you to practice conditional branches.

### Sample Code with Branches

Figure ISA-10 shows code with an unconditional branch instruction (`bal`) and a conditional `ble` (branch less than or equal) instruction. The `pc` counts `0x100`, `0x104`, and `0x108`. The conditional branch (`ble`) at address `0x108` examines flags in the `cpsr` set by the `cmp` instruction at address `0x104`. If `r0` is greater than 5, the `PC` is incremented to `0x10C`; otherwise the address `0x110` is placed in the `pc`. The unconditional branch (`bal`) at address `0x114` does not examine the `cpsr`. It places a `0x100` in the `pc`. Figure ISA-11 shows the Charm branch instructions.  

```
loop:
0x100 add r0,r0,#1				while (1) {
0x104 cmp r0,#5				    r0++;
0x108 ble skip				    if (r0 > 5)
0x10C add r0,r0,#1				        r0++;
Skip:						}
0x110 mov r10,r0
0x114 bal loop
```

#### Figure ISA-10. Sample code with `ble` and `bal` Instructions

### Conditional Branches and the cpsr

Charm conditional branches are based upon the `Z` and `N` bits in the `cpsr`, which needs some explanation. For example, when you compare two registers (`cmp` `r0,` `r2`), `r2` is subtracted from `r0`. If the result is 0 the `Z` bit is set and the `N` bit is reset. If the result is positive, the `Z` bit and `N` bit are reset. If the result is negative, the `Z` bit is reset and the `N` bit is set. The description using the `Z` and `N` bits matches your intuition of the branch mnemonic. For example, `beq` is branch on equal, `bne` is branch on not equal, `blt` is branch on less than, `ble` is branch on less than or equal, `bgt` is branch on greater than, and `bge` is branch on greater than or equal. `bal` is a branch always.

### Branch for a Function Call

The `blr` instruction is used for function calls, and it is described in detail in Assembly Programming - Function Calls.

### Branch Instruction Formats

```
    opcd: instruction		instruction semantics

```

* `0x?0: bal dest`		set `PC` to `dest`
* `0x?1: beq dest`		set `PC` to `dest` if `Z == 1`
* `0x?2: bne dest`		set `PC` to `dest` if `Z == 0`
* `0x?3: blt dest`		set `PC` to `dest` if `N != V`
* `0x?4: ble dest`		set `PC` to `dest` if `(Z == 1) or (N != V)`
* `0x?5: bgt dest`		set `PC` to `dest` if `(Z == 0) and (N == V)`
* `0x?6: bge dest`		set `PC` to `dest` if `N == V`
* `0x?7: blr dest`		set `lr` to `pc+4`, set `pc` to `dest`

```
   dest can be 
    opcd: dest value		dest value semantics

```

* `0x9?: `label or number 		Value that translates to an address place in the `pc`
* `0xa?: [rd] 			`Value in register `rd` that is placed in the `pc`
* `0xb?: !`label			Value that translates to an offset from the `pc` (pc relative)

#### Figure ISA-11. Charm Branch Instructions

### PC Relative Branches

Consider the following Chasm code to see the difference between `bal` `loop` and `bal` `!loop`

```
.label loop
0x200 mov r0, #4
0x204 bal loop    // Branch to an addr	0x80000200 dest is 0x200
0x208 bal !loop   // Branch to pc relative	0x90fffff8 dest is pc - 8
```
The bottom 24 bits of `bal` `loop` is a 24-bit address, which is `0x200` in this example. The bottom 24 bits of `bal` `!loop` is a 24-bit two’s complement number. The `0xfffff8` is -8, which is added to the current value of the PC, which is `0x208` in this example, to create the destination address of `0x200`. The Charm assembly programming we do uses the `bal` `loop` format.
