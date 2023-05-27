# Assembly If Statements

## Introduction

Programs have three primary forms of flow of control - sequential flow (one statement after another), conditional flow (an `if` or `switch` statement), and loops (`while`, `do` `while`, `for`). Programming an if-then-else statement in assembly requires using compare instructions to set condition flags in the status register, which is the `cpsr` in Charm. Conditional branch instructions examine the `cpsr` condition flags, branching conditionally depending on the values of the flats. Unconditional branch instructions do not examine the `cpsr` condition flags - they just branch. Figure ISA-15 shows a diagram of an if-then-else statement and the general assembly pattern. The false statements execute when the expression evaluates to 0, and the true statements execute when the expression evaluates to a value other than 0. 

[[images/ifthenelsePattern.jpg|If-then-else Pattern]]

#### Figure ISA-15. If-then-else Diagram with Assembly Pattern

## If-Then-Else - C and Assembly

Figure ISA-16 shows C code implementing an if-then-else statement. The if-then-else is implemented a traditional way on the left, and using C labels and goto statements on the right. The C labels and goto statements are similar to how you program using assembly code. Figure ISA-17 shows Charm assembly code that corresponds to C code. In the assembly code, the `int` variables `a`, `b`, and `c` are located at addresses `0x100`, `0x104`, and `0x108`. The assembly code accesses the variables in two ways. The first technique uses addresses in the `ldr` and `str` instructions. This is equivalent to static variables in C. The second technique uses offsets from register `r13`. The `ldr/str` instructions use the address mode `[r13,#off]` to access the variables, where `r13` contains a base address. When `r13` contains `0x100`, `a` is at offset `0`, `b` is at offset `4`, and `c` is at offset `8`. I selected `r13` because it is the stack pointer (`sp`), which we use in the Section **Assembly Programming Stacks**. Local variables of functions are allocated on the stack, and we use the stack pointer to allocate stacks when studying assembly functions.

```
int a = 40;				int a = 40;
int b = 25;				int b = 25;
if (a <= b)				if (a > b)
					   Goto else_part
   a -= b;				   a -= b;
					   goto end_if;
else					else_part:
   b += a;				   b += a;
					end_if:
int c = a + b;				int c = a + b;
```
#### Figure ISA-16. C Code of if-then-else Statement

```
.label code
// access a, b, c via static addresses
ldr r0, a             // r0 is a
ldr r1, b             // r1 is b
cmp r0, r1            // compare a and b
bgt else1             // branch > to else
sub r0, r0, r1        // r0 gets a-b
str r0, a             // update a
bal endif1            // branch around else code
.label else1
add r0, r0, r1        // r0 gets a+b
str r0, b             // update b 
.label endif1
ldr r0, a             // r0 is a
ldr r1, b             // r1 is b
add r0, r0, r1        // r0 gets a+b
str r0, c             // c = a + b
mva r13, a            // r13 points to a
// Repeat code, but access a, b, c via r13
ldr r0, [r13,#0]      // r0 is a
ldr r1, [r13,#4]      // r1 is b
cmp r0, r1            // compare a and b
bgt else2             // branch > to else
sub r0, r0, r1        // r0 gets a-b
str r0, [r13,#0]      // update a
bal endif2            // branch around else code
.label else2
add r0, r0, r1        // r0 gets a+b
str r0, [r13,#4]      // update b 
.label endif2
ldr r0, [r13,#0]      // r0 is a
ldr r1, [r13,#4]      // r1 is b
add r0, r0, r1        // r0 gets a+b
str r0, [r13,#8]      // c = a + b
.label end
bal end
```

#### Figure ISA-17. Charm Assembly Code of if-then-else Statement

When writing assembly for an if-then-else, you can place the else portion in front of the then. For example, the assembly code in Figure ISA-17 can be programmed as follows.

```
ldr r0, a             // r0 is a
ldr r1, b             // r1 is b
cmp r0, r1            // compare a and b
ble then              // branch <= to then
                      // else code is here
bal endif
.label then
                      // then code is here
.label endif

