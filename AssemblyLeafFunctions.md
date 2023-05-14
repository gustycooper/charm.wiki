# Assembly Programming - Leaf Functions

## Introduction

Writing assembly code for functions requires several features - some are hardware (or ISA) support and some are conventions. 

* The ISA must provide some mechanism that allows the called function to return to the calling function. We know how to branch to destination addresses, but a function call is more than a simple branch. The function call must save the return address someplace so that the called function can “branch” back to the location immediately after the function call.
* The function call semantics must establish conventions that define passing arguments from the calling function to the called function. Most functions define parameters, and the function call passes arguments to those parameters. How does the calling function pass the arguments to the parameters? A convention defines this. 
* Conventions for returning values from the called function to the calling function. Many functions return a value. How does the called function return a value to the calling function? A convention defines this. 
* Conventions and algorithms for establishing stack space for local variables. Most functions have local variables, and often functions must share registers. How does a function allocate space for its local variables? How do the called function and calling function share registers? A convention defines these things. 

## Charm Calling Conventions[^1]

Charm calling conventions define a protocol between a calling function and a called function. Table ISA-21 summarizes the calling conventions which define

* How arguments from the calling function are passed to their corresponding parameters in the called function.
* How values are returned from the called function to the calling function.
* How registers are used across function calls. Charm has 16 registers that are shared by functions. The function `main` has variables and temporary values in registers when it calls `printf`. We do not want `printf` to overwrite the values of registers `main` is currently using. The calling conventions define ways that allow functions to call one another without messing up each other's registers. The called function can immediately use some registers, which means the calling function must save them; while the called function must save and restore the values of other registers.
* How functions allocate space for their local variables. Local variables are allocated on a stack. Each call to a function allocates space for its local variables. This allows regular functions and recursive functions to properly compute their values.

### Passing Arguments to Parameters

The registers `r0` through `r3` are used for passing upto four arguments to the first four parameters of a function. For example, if the called function has two parameters, the calling function places the two arguments into `r0` and `r1`. The called function accesses `r0` and `r1` for the values.  If more than four arguments are needed, they must go on the stack. Also, passing a large argument (e.g., a `struct`) is copied to the stack.

### Functions Returning Values

The registers `r0` through `r3` are also used to return values. An `int` is 32-bits, which is the size of Charm registers, so a function returning an `int` places the return value in `r0`. If the return value is too large - for example we want to return a large `struct` - the convention has the calling function pass a pointer to the calling function’s `struct` as a hidden parameter. The called function copies the computed value to the calling function’s `struct`.

### Scratch Registers

In addition to passing arguments and returning values, `r0` through `r3` are scratch registers. The called function can use `r0` through `r3` however it wants. If the calling function has values in `r0` through `r3` that it wants preserved across the function call, the calling function must save and restore the registers.

### Registers that Must Be Preserved

The registers `r4` through `r12` are used for local values and temporary results; however, they must be preserved across function calls. When a called function uses one of the registers `r4` through `r12`, the called function must save the value on its stack and restore the value before returning to the called function. This ensures that whatever values the calling function has in registers `r4` through `r12` are still present when the called function returns.

### Special Purpose Registers

There are several registers that have special purposes. The registers can be used in Charm instructions.

* Register `r13` is the stack pointer.
* Register `r14` is the link register.
* Register `r15` is the PC.

_Explanation of ARM Intra Procedure Register_ - ARM A32 allocates register `r12` is the inter procedure call scratch register. Normally functions are called with PC-relative addressing, which has a range of 32MB. When linking a large program, one function may call another that is more than 32MB away. The linker can generate code to put a 32-bit address in r12 and use it to branch to the function. r12 is not preserved across function calls. A function can use r12 as a scratch register just like r0 through r3.

<table>
  <tr>
   <td>Register
   </td>
   <td>Use
   </td>
  </tr>
  <tr>
   <td><code>r0 - r3</code>
   </td>
   <td>Scratch registers, arguments/return values, not preserved across function calls.
   </td>
  </tr>
  <tr>
   <td><code>r4 - r12</code>
   </td>
   <td>Used to hold local variables, temporary values, preserved across function calls
   </td>
  </tr>
  <tr>
   <td><code>r13</code>
   </td>
   <td>Stack pointer
   </td>
  </tr>
  <tr>
   <td><code>r14</code>
   </td>
   <td>Link register
   </td>
  </tr>
  <tr>
   <td><code>r15</code>
   </td>
   <td>Program counter
   </td>
  </tr>
</table>

#### Table ISA-21. Charm Register Conventions	

## Functions - Call and Return 

The regular branch instructions (`bal`, `beq`, etc.) change the flow of control by placing the destination address in the `pc`.  The **_branch_** **_and_** **_link_** instruction (**<code><em>blr</em></code></strong>) is used to call a function. The <code>blr</code> instruction saves the return address in the link register (<code>r14/lr</code>) before placing the destination address in the <code>pc</code>. The return address is the address of the instruction immediately following the <code>blr</code> instruction. Figure ISA-22 shows C and assembly performing a function call. The C calling <code>function</code> calls <code>compute</code> by the statement <code>x</code> <code>=</code> <code>compute();</code> The C function <code>compute</code> performs its computations and returns a value with the statement <code>return</code> <code>ans;</code> The assembly code calling <code>function</code> calls <code>compute</code> with the instruction <code>blr</code> <code>compute</code> located at address <code>0x104</code>. The <code>blr</code> <code>compute</code> instruction places the return address (<code>0x108</code>) into the link register (<code>r14</code>) and places the address of <code>compute</code> (<code>0x400</code>) in the <code>r15</code> (<code>pc</code>). This causes <code>compute</code>’s instructions located at address <code>0x400</code> to enter the fetch, decode, and execute cycle. The function <code>compute</code> returns to the calling function by moving the value in <code>r14</code> to <code>r15</code>. Since <code>r15</code> is the <code>pc</code>, this returns to the instruction immediately after the <code>blr</code>. In this example, <code>0x108</code> is moved to the <code>r15</code>, which returns to the instruction after the <code>blr</code> instruction. Figure ISA-22 also demonstrates a convention for returning values from functions. The computed value is placed in <code>r0</code>. The code at address <code>0x108</code> stores the value of <code>r0</code> into the variable <code>x</code>, which is located on the function’s stack at offset 0. Notice that there is only one <code>r14</code>. If the function <code>compute</code> calls another function, <code>compute</code> must save <code>r14</code> on the stack and restore it prior to executing the <code>mov</code> <code>r15,</code> <code>r14</code> instruction because the subsequent <code>blr</code> overwrites the value in <code>r14</code>. We learn how to do this in Section <strong>Assembly Programming - Stacks</strong>.

[[images/leafFunctionCallReturn.jpg|Leaf Function Call Return]]

#### Figure ISA-22. bl Instruction

## Charm Assembly - Function Example - add3

Figure ISA-23 shows assembly and C code that defines and calls a function. The function `add3` has three `int` parameters and returns the sum of the parameters. Following the Charm calling conventions, the arguments `a`, `b`, and `c` are passed in registers `r0`, `r1`, and `r2`. The function `add3` adds the three registers in two consecutive `add` instructions. The calling conventions require the return value be placed in `r0`, and the second `add` instruction does this. The `mov` `r15,` `r14` instruction returns from `add3` to the calling function.

### C Code for add3

```
int add3(int a, int b, int c) {
    return a + b + c;
}
```

### Charm Assembly Code for add3

```
.data 0x100
.label a
16 // int a = 16;
.label b
32 // int b = 32;
.label c
48 // int c = 48;
// code at 0x200
.label d1
0  // int d1 = 0;
.label d2
0  // int d2 = 0;
.text 0x200
.label code
// place arguments a, b, and c in registers r0, r1, r2 
ldr r0, a           // r0 is a, using address in instruction
ldr r1, b           // r1 is b, using address in instruction
ldr r2, c           // r2 is c, using address in instruction
blr add3            // call add3, a, b, and c are in r0, r1, and r2
str r0, d1          // updated d1, sum from add3 is in r0
mva r13, a          // r13 points to a
// place arguments a, b, and c in registers r0, r1, r2 
ldr r0, [r13,#0]    // r0 is a, using r13 as base register
ldr r1, [r13,#4]    // r1 is b, using r13 as a base register
ldr r2, [r13,#8]    // r2 is c, using r13 as a base register
blr add3            // call add3, a, b, and c are in r0, r1, and r2
str r0, [r13,#0x10] // update d2, sum from add3 is in r0
.label end
bal end             // branch to self
// Define the function add3
// add3 parameters are placed in registers r0, r1, r2 by calling function
.label add3         // int add3(int x, int y, int z) {
add r0, r0, r1      //    return x + y + z;
add r0, r0, r2      // } // sum is in r0
mov r15, r14        // return from add3
```

#### Figure ISA-23. Assembly Function Definition and Call Example - add3

## Charm Assembly - Function Example - largest

The C code for this assembly is given by the following

### C Code for largest

```
int ia = {1,2,3,4,5,6,7,8,9,10};
int main() {
  int l = largest(ia, 10);
}
int largest(int *a, int size) {
  int l = a[0];
  for (int i = 0; i < size; i++)
    if (a[i] > l)
      l = a[i];
  return;
}
```

### Charm Assembly Code for largest

Figure ISA-24 provides the assembly code for the C code provided in above. Notice that the `largest` function violates the Charm calling conventions. It uses registers `r4` and `r5` without saving them on the stack. In this case, `largest` does not mess up the calling function because `main` is not using `r4` and `r5`. We will learn how to save registers `r4` and `r5` on the stack in the next section - **Stacks**. Saving `r4` and `r5` on the stack adheres to Charm’s calling conventions.

```
.data 0x100
.label l1
0  // int l1 = 0;
.label l2
0  // int l2 = 0;
.label size
10 // 28, int size = 10;
.label ia
// int ia[] = {1,2,3,4,5,6,7,8,9,10};
1  //  0 - offset from the start of data
2  //  4
3  //  8
4  //  c
5  // 10
6  // 14
7  // 18
8  // 1c
9  // 20
10 // 24
// code at 0x200
.text 0x200
.label code
.label main
mva r0, ia          // r0 has address of ia
ldr r1, size        // r1 has size of ia
blr largest
str r0, l1          // l1 = largest(ia,10);
mva r13, ia
mov r0, r13
ldr r1, size        // r1 has size of ia
blr largest
str r0, [r13, #-8]  // l1 = largest(ia,10);
.label end
bal end             // endless loop

.label largest
ldr r2, [r0]        // r2 is largest
mov r4, r0          // put address of a in r4
mov r3, #0          // i = 0
.label loop
cmp r3, r1          // compare i to size
bge endloop         // continue looping until i >= size
ldr r5, [r4],#4     // put ia[i] in r5, post increment r4
cmp r5, r2          // cmp ia[i] to largest
blt skip
mov r2, r5          // update largest
.label skip
mov r5, #1          // r5 has 1
add r3, r3, r5      // add 1 to i
bal loop            // continue looping until i >= size
.label endloop
mov r0, r2          // place largest in r0
mov r15, r14        // return to caller
```

#### Figure ISA-24. Assembly Function Definition and Call Example - largest

<!-- Footnotes themselves at the bottom. -->
## Notes

[^1]:
     To see the ARM A32 calling conventions [https://en.wikipedia.org/wiki/Calling_convention](https://en.wikipedia.org/wiki/Calling_convention)

