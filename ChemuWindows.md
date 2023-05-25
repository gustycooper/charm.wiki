## Chemun Windows

Figure ISA-14.5 shows the windows when running `chemun`. The Registers sub window shows all registers and their values in the Registers portion of the sub window. The values change as you step through your program. The Registers sub window also shows a memory address that was just changed by a store instruction in the Memory Changed portion. The previous and new values are shown. When a store instruction is not executed, the Memory Changed displays hex f’s. The Instructions sub window shows a 11 instruction pipeline with the instruction pointed to by the `pc` highlighted in red. The five previous instructions and the five next instructions are shown. As you step through your program the displayed instructions are updated. When the instruction pointed to by the `pc` is a branch instruction, the 5 next instructions and the 5 instructions of the branch’s destination are displayed. The Commands sub window is where you type Chemu commands. The results of Chemu commands are displayed in the Results window. `Chemut` displays the same information, but it scrolls in the terminal window. 

[[images/chemunwindows.png|Chemun Windows]]

#### Figure ISA-14. Chemun Windows

