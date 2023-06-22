### Kernel Mode Instruction Formats

* `ker` - The `ker` instruction changes the CPU mode from user to kernel and starts executing the Charm OS (ChOS). The CPU must be in user mode for a `ker` instruction; otherwise an illegal instruction is generated. The operand on the `ker` instruction requests OS services (such as I/O or malloc). See the ChOS (Charm OS) for services. The `ker` instruction generates a synchronous interrupt and changes mode in the `cpsr` from user to kernel. The base address of the OS is the first entry in the interrupt vector table. See section **Charm Interrupt Vector Table**.
* `ioi` - The `ioi` instruction is used by ChOS to perform I/O. The CPU must be in kernel mode for an `ioi` instruction; otherwise an illegal instruction is generated.
* `srg` - The `srg` instruction is used by ChOS to set/reset bits in the status register (cpsr). The CPU must be in kernel mode for an `srg` instruction; otherwise an illegal instruction is generated. ChOS used `srg` to return from kernel mode to user mode.
* `mkd` - The `mkd` instruction is used to move a regular register to a kernel register. See the section Charm ISA `mkd` and `mks` Instructions for more information on the `mkd` instruction.
* `mks` - The `mks` instruction is used to move a kernel register to a regular register. See the section Charm ISA `mkd` and `mks` Instructions for more information on the `mks` instruction.
* `rfi` - The `rfi` instruction is used to return from an interrupt. See the section Charm ISA Interrupt Structure for more information on the `rfi` instruction.

    ```
    opcd: instruction		instruction semantics
    ```

* <code>0xc0: ker <em>imm<sub>20</sub>_`		<code>r0←<em>imm<sub>20</sub>_, r14←return addr, r15←`OS base addr
* <code>0xc1: srg <em>imm<sub>20</sub>_`		<code>bits 0 to 5 of <em>imm<sub>20</sub>_ `used to set/reset cpsr bits \
				`bit 5` - 1 set bit in cpsr, 0 clear bit in cpsr

    				`bit 0,1,2,3,4` - bit position to set/clear

* <code>0xc2: ioi <em>imm<sub>20</sub>_`		perform I/O at I/O location _imm<sub>20<code>,</code></sub>imm<sub>20<code> </code></sub>_determines I/O


#### Figure ISA-12. Kernel Mode Instructions
