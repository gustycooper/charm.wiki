# Assembly Programming - Functions with Stacks

## Introduction

Figure ISA-25 shows memory sections of an executable program. This module focuses on the stack section. The **_stack_** contains the parameters and local variables of functions. A function has an entry sequence and an exit sequence. Your C programming does not create these sequences. They are created by the C compiler. The entry sequence adjusts the stack pointer to allocate (create or carve) space on the stack for the function’s parameters, local variables, and registers that must be preserved. The entry sequence also initializes local variables to match the initialization of your C function definitions, e.g., `int x = 10;` The exit sequence restores registers and deallocates the stack so that the stack pointer correctly points to the stack of the function making the call, **_Activation_** **_record_** and **_stack_** **_frame_** are other terms used for a function’s stack. I often use the phrase carving a stack. The C compiler creates the function entry sequence in accordance with the conventions. When you initialize variables that are local to a function, the function entry sequence contains code that stores the initialized values in the variables. Figure ISA-30 has a function entry sequence that initializes `main`’s local variables `a`, `b`, and `sum`. 

## Compile Time Stack Sizes

The stack sizes of functions are determined statically at compile time and not dynamically at runtime. The compiler determines the stack using the sizes of variables and registers. For example, if a Charm function has an `int` `a[50]`, `double` `d1,` `d2`, and `char` `*p`, we know these variables require 220 bytes - 200 for the array `a`, 16 for the two doubles `d1` and `d2`, and 4 for the pointer `p`. Realize that pointers on Charm are 4 bytes, but they are 8 bytes on 64-bit CPUs like Intel and the ARMs used on mobile phones.

When we write Charm assembly for functions with stacks, we also determine the stack size statically.

### Charm Stack Pointer - Register 13

When an OS (such as Linux and MS-Windows) starts a process running, the OS allocates space for the process’s stack and places the initial stack address in a register which is the stack pointer. For a C `main` function with `argc` and `argv` parameters, the OS establishes the arguments passed from the command shell on the stack. Charm conventions use `r13` as the stack pointer, which can be referred to in Charm assembly programming as `r13` or `sp`.  The Charm `.stack` directive is used to establish the initial address that is placed in `r13`. By convention, the Charm stack begins in high memory and grows toward low memory[^1]. In the future, the Charm heap will begin in memory lower than the stack and grows toward high memory. Thus the stack and heap grow toward each other prolonging a collision. 

### Application Binary Interface (ABI)

We covered Charm calling conventions in the section **Assembly Functions**. We discussed the sizes of data types in Module C Primitive Types and Memory. You can collect calling conventions, memory layout, register conventions, and stacks into an **_Application_** **_Binary Interface_** (**_ABI_**), which is a standard that OSes and compilers follow when calling functions and returning from functions. When compilers adhere to the ABI, you can mix objects or binaries from different languages together into a single program.

Charm is an isolated learning environment so it does not really have a true ABI, but what can be considered an ABI in section **Calling** **Conventions**. The function `largest.s` in Figure ISA-24 does not adhere to the Charm calling conventions because it uses registers `r4` and `r5` without saving them on the stack. In this case, `largest` does not mess up the calling function `main`, because `main` is not using `r4` and `r5`. Writing general assembly cannot assume the calling function is not using `r4` and `r5`. In learning how to manipulate the stack, we can correct `largest` to follow the Charm calling conventions, which means saving `r4` and `r5` on the stack and restoring them to their previous values prior to returning. 

[[images/memorySections.jpg|Memory Sections]]

#### Figure ISA-25. Memory Sections of an Executable Program

## Stacks and Memory

A stack exhibits **_Last In First Out_** (**_LIFO_**) behavior. Figures ISA-26 and ISA-27 demonstrate a stack from function calls perspective. When the code in Figure ISA-26 runs, execution starts in `main`, then goes to `h`, then `g`, then `f`. When the functions begin to return, the chain of execution then goes back from `f`, back to `g`, then `h` and finally back to `main` where the program ends. Notice in Figure ISA-27 how the same memory locations are reused. The function `g` has a stack on top of `h`. When `g` returns to `h` and `h` calls `f`, `f`‘s stack reuses the memory used by `g`’s stack. Any local variables in `f` that have not been initialized, have whatever values were left in memory by `g`. You should not use local variables that have not been initialized because their values are nondeterministic.


```
void f(int x) { printf("%d", x); }
void g(int x) { f(x + 1) }
void h(int x) { g(x * 2); f(x); }
int main( ) { h(7); return 0; }
```

#### Figure ISA-26. Function Code for main, f, g, and h.

[[images/stackGrowShrink.jpg|Stack Growing and Shrinking]]

#### Figure ISA-27. Stack Growing and Shrinking

## Functions Calling Functions 

In the **Assembly Functions** section, we learned how to use the `blr` instruction to call a function and return from the function by moving the return address to the `pc`. Figure ISA-28 shows `main` calling `add`, which calls `do_something`. The `blr` `add2` instruction in `main` places the return address into the link register (`r14`) and places address of `add2` in the `pc` (`r15`). `add2` returns to `main` by moving the return address in `r14` to `r15`. Unfortunately, `add2` calls `do_something` with a `blr` instruction, which overwrites `r14`. The function entry sequence of `add2` must save the return address on the stack so that it may be restored to properly return. Figure ISA-29 shows a pictorial version of the link register (`r14`) being overwritten by a subsequent function call


```
void do_something() {
    printf("Hello World");
}
int add2(int a, int b) {				.label add2
    int sum = a+b;
    do_something();				bl do_something
    if (sum == 4)
       a = sum;
    else
       a = -sum; 
    return a+b; 					mov r15, r14
}
int statica = 1, staticb = 2, staticsum = 0;
int main() {						.label main
    int a = 1, b = 2, sum = 0;
    staticsum = add2(statica, staticb); 	bl add2
    sum = add2(a, b);				bl add2
    return 1;
} 
```



#### Figure ISA-28. Function main calls add, which calls do_something

[[images/overwriteLR.jpg|Function Call Overwrite LR]]

#### Figure ISA-29. Function main calls compute, which calls comput2

## Stack Creation in Assembly - add2, do_something

The function `add2` in Figure ISA-28 requires a stack of 16 bytes. `add2` has two `int` parameters and one `int` local variable, which require 12 bytes of stack space. The stack must also save the link register (`r14`), which is another 4 bytes. Figure ISA-30 shows assembly code for `do_something`, `add2` and `main`. `do_something` and `add2` have function entry and exit sequences that allocate and deallocate a stack. `main` has a function entry sequence. `main's `function exit sequence has been omitted so that the `sp` has the address of `main`’s stack at the end of execution so you can examine the local variables.

```
// define start address of stack
.stack 0x5000
// data at 0x100
.data 0x100
.label statica
10  // int statica = 10;
.label staticb
20  // int staticb = 20;
.label staticsum
0  // int staticsum = 0;
.label strfmt
.string //Hello World\n
// code at 0x200
.text 0x200
.label code
.label do_something
sub r13,r13,#4   // allocate stack space of 4 to hold lr
str r14,[r13]    // save lr on stck
// function entry sequence is previous two instructions
mva r1, strfmt   // addr of strfmt to r1 -> function body
ker 0x11         // call printf          -> function body
// function exit sequence is the next three instructions
ldr r14,[r13]    // restore lr from stack
add r13,r13,#4   // deallocate stack
mov r15, r14     // return

.label add2
sub r13,r13,#16  // allocate stack space of 16
str r0,[r13,#0]  // Put a on stk
str r1,[r13,#4]  // Put b on stk
// sum is at [r13,#8]
str lr,[r13,#12] // put lr on stk
// function entry sequence is previous four instructions
add r2,r0,r1    // a+b into r2            -> function body
str r2,[r13,#8] // sum = a+b              -> function body
blr do_something // bl do_something       -> function body
ldr r0,[r13,#8] // put sum in r0          -> function body
cmp r0,#4       // cmp sum to 4           -> function body
bne else                                  -> function body
str r0,[r13]    // a = sum                -> function body
bal endif                                 -> function body
.label else                               -> function body
mov r1,0                                  -> function body
sub r0,r1,r0    // rev: 0-r0              -> function body
str r0,[r13]    // a = -sum               -> function body
.label endif                              -> function body
ldr r1,[r13,#4] // put b into r1          -> function body
add r0,r0,r1    // a+b to r0              -> function body
// function exit sequence is the next three instructions
ldr lr,[r13,#12] // restore lr
add r13,r13,#16 // deallocate stack, restore r13 to prev value
mov r15, r14    // return
.text 0x300
.label main
sub r13,r13,#16 // stack space, a, b, sum, and lr on stack
mov r0,1
str r0,[r13]    // int a = 1;
mov r0,2
str r0,[r13,#4] // int b = 2;
mov r0,#0
str r0,[r13,#8] // int sum = 0;
str r14,[r13,12] // save lr
// function entry sequence is previous eight instructions
ldr r0,[r13]    // put a into r0           -> function body
ldr r1,[r13,#4] // put b into r1           -> function body
blr add2        // call add2               -> function body
str r0,[r13,#8] // sum=returned val        -> function body
ldr r0,statica  // put statica into r0     -> function body
ldr r1,staticb  // put staticb into r0     -> function body
blr add2        // call add2               -> function body
str r0,staticsum // staticsum=return val   -> function body
// main does not deallocate stack so we can examine sum
// d the value that is in r13
.label end
bal end
```
#### Figure ISA-30. Assembly for main calls add, which calls do_something

Figure ISA-31 shows a pictorial representation of the stack for the code in Figure ISA-30 as it is using `emu`’s eOS, which defines the stack beginning at `0x4000` and growing toward low member.

[[images/stackMainAdd.jpg|Stacks for main and add]]

#### Figure ISA-31. Pictorial of stack for main calls add, which calls do_something

## Stack Creation in Assembly - largest

This section presents Charm assembly code that computes the largest value in an array. The function largest has two parameters: the address of an array and the number of elements in the array. The function largest returns the largest number in the array. Figure ISA-32 contains the C code as a comment and the corresponding Charm assembly code. The Charm assembly code uses the ChOS kernel service to `printf` the largest element of the array. The bolded, red-font lines in Figure ISA-32 show how to call the ChOS `printf` service. The array `ia` in `main` is on `main`’s stack. The array must be allocated and initialized in the function entry sequence of `main`. 

```
// figisa32.s
// int largest(int *ia, int size) {
//   int l = ia[0];
//   for (int i = 0; i < size; i++)
//     if (ia[i] > l)
//       l = ia[i];
//   return l;
// }
// int main() {
//   int ia[] = {1,2,3,4,80,6,7,8,9,10};
//   scanf("%d", &ia[4]);
//   int l = largest(ia, 10);
//   printf("largest: %d\n", l);
//   return 0;
// }

.stack 0x5000
.data 0x100
.label printffmt
.string //largest: %d\n

.text 0x200
.label code
.label main
// int ia[] = {1,2,3,4,80,6,7,8,9,10};
sub r13, r13, #48 // space for ia[10], largest, and r14
// The array ia must be initialized
mov r2, #1
str r2, [r13, #0]   // ia[0] = 1
mov r2, #2
str r2, [r13, #4]   // ia[1] = 2
mov r2, #3
str r2, [r13, #8]   // ia[2] = 3
mov r2, #4
str r2, [r13, #12]  // ia[3] = 4
mov r2, #80
str r2, [r13, #16]  // ia[4] = 80
mov r2, #6
str r2, [r13, #20]  // ia[5] = 6
mov r2, #7
str r2, [r13, #24]  // ia[6] = 7
mov r2, #8
str r2, [r13, #28]  // ia[7] = 8
mov r2, #9
str r2, [r13, #32]  // ia[8] = 9
mov r2, #10
str r2, [r13, #36]  // ia[9] = 10
// int largest = 0;
mov r2, #0
str r2, [r13, #40]  // largest = 0
str r14, [r13, #44] // save LR on stack
// function entry sequence is the previous instructions
//mva r1, scanffmt   // r1 has format string
//mva r2, inval     // r2 has addr of where to read int
//ker #0x10         // call scanf
//ldr r0, inval
//str r0, [r13, #16]  // ia[4] = user's input
mov r0, r13         // put address of ia in r0
mov r1, #10         // put size of ia in r1
blr largest
str r0, [r13, #0x28] // int largest = largest(ia,10);
mva r1, printffmt   // r1 has format string
mov r2, r0          // r2 has largest
ker #0x11           // call printf largest
// main does not deallocate stack so we can examine local variables
.label end
bal end               // endless loop

// r0 has address of int array
// r1 has num of elements in array
.label largest
sub r13, r13, #20   // space for largest, i, r4, r5, and lr
str r4, [r13, #8]   // save r4 on stack
str r5, [r13, #12]  // save r5 on stack
str r14, [r13, #16] // save lr on stack
// function entry sequence is the previous instructions
ldr r2, [r0]
str r2, [r13, #0]   // int largest = a[0]
mov r4, r0          // put address of a in r4
mov r3, #0
str r3, [r13, #4]   // for (int i = 0;
.label loop
ldr r5, [r4],#4     // put ia[i] in r5, post increment r4
cmp r5, r2          // if ia[i] < largest 
blt skip
mov r2, r5          // update largest
str r2, [r13, #0]   // largest = a[i]
.label skip
add r3, r3, #1
str r3, [r13, #4]   // for ( ; ; i++)
cmp r3, r1          // for( ; i < size; )
blt loop            // continue looping until i >= size
// function exit sequence is the next seven instructions
mov r0, r2          // place largest in r0
ldr r4, [r13, #8]   // restore r4
ldr r5, [r13, #12]  // restore r5
ldr r14, [r13, #16] // restore lr
add r13, r13, #20   // restore r13
mov r15, r14        // return to caller
```
#### Figure ISA-32. Assembly Code for main and largest

<!-- Footnotes themselves at the bottom. -->
## Notes

[^1]:
     Function stacks beginning in high memory and growing downward is a long standing convention. You could easily implement a function stack starting in low memory and growing upward.
