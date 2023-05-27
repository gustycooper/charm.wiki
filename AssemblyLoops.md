# Assembly Loop Statements

## Introduction

Programs have three primary forms of flow of control - sequential flow (one statement after another), conditional flow (an `if` or `switch` statement), and loops (`while`, `do` `while`, `for`). Programming a loop statement in assembly requires using compare instructions to set condition flags in the CPSR, conditional branch instructions that examine the CPSR condition flags, and unconditional branch instructions. This section presents several example loops. First the C version of the loop is presented, followed by the Charm assembly version. The C code is presented as “snippets,” which is the code for the loop, but it is not contained in a `main` function. You cannot execute the C code as presented, but you can place it within a `main` and do so. The corresponding Charm assembly can be assembled and executed in Chemu.

## While Loop - Sum of 1 to N

The following code shows a while loop that computes the summation of the numbers 1 to 10. The variable `bounds` specifies the upper limit of the summation. You can change bounds to 16 and the algorithm computes the summation from 1 to 15. The C code is shown first. The C code on the left is a traditional while loop. The C code on the right has rewritten the while loop using labels, ifs, and gotos. The C code on the right is similar to how we create the Charm assembly code.

### C Code - While Loop - Sum of 1 to N

Traditional While Loop			While Loop with Labels and Gotos

```
int sum = 0, i = 1, bounds 11;       int sum = 0, i = 1, bounds 11;
while (i < bounds) {		     whileloop:
  sum += i;			     if (i >= bounds) goto endwhile;
  i++;					sum += i;
}					goto whileloop;
        			     endwhile:
int finalanswer = sum;		     int finalanswer = sum;
```

### Charm Assembly Code - While Loop - Sum of 1 to N

```
// Define static data section to begin at address 0x100
.data 0x100
.label sum
0 // int sum = 0;
.label i
1 // int i = 1;
.label finalanswer
0 // int finalanswer = 0;
.label bounds
11  // int bounds = 11;
// code at 0x200
.text 0x200
.label code
ldr r0, i
ldr r1, bounds
.label loop1
cmp r0, r1            // compare i to bounds
bge endloop1          // exit loop on >=
ldr r2, sum           // put sum in r2
add r2, r2, r0        // r2 gets sum+i
str r2, sum           // sum += i
add r0, r0, 1         // i++
str r0, i             // update i
bal loop1             // branch to loop start
.label endloop1
str r2, finalanswer   // update finalanswer
// Repeat previous code using base register
mva r13, sum          // r13 points to sum
mov r0, #0
str r0, [r13,#0]      // sum = 0
mov r0, #1
str r0, [r13,#4]      // i = 1
mov r1, #11           // loop bounds
str r1, [r13,#12]     // bounds = 11
.label loop2
cmp r0, r1            // compare i to 11
bge endloop2          // exit loop on >=
ldr r2, [r13,#0]      // put sum in r2
add r2, r0, r2        // r2 gets sum+i
str r2, [r13,#0]      // sum += i
add r0, r0, 1         // i++
str r0, [r13,#4]      // update i
bal loop2             // branch to loop start
.label endloop2
str r2, [r13,#8]      // update finalanswer
.label end
bal end
```

#### Figure ISA-18. Charm Assembly Code of while loop

## While Loop - Euclid’s GCD

This sample is a while loop that computes Euclid’s greatest common denominator (GCD).  The GCD of 10 and 5 is 5.  The GCD of 8 and 10 is 2.  The GCD of 13 and 31 is 1.

### C Code for Euclid’s GCD

```
int a = 40;
int b = 25;
while (a != b) {
  if (a > b) 
    a -= b;
  else
    b -= a;
}
int finalanswer = a; // a == b at this point
```

### Charm Assembly Code for Euclid’s GCD

```
.data 0x100
.label a
40 // int a = 40;
.label b
25 // int b = 25;
.label finalanswer
0
.text 0x200
.label code
ldr r0, a             // r0 is a
ldr r1, b             // r1 is b
.label gcd1
cmp r0, r1            // compare a to b
beq endloop1
blt isless1
sub r0, r0, r1        // a -= b
bal gcd1
.label isless1
sub r1, r1, r0        // b -= a
bal gcd1
.label endloop1
str r0, finalanswer   // update finalanswer
mva r13, a            // r13 points to a
ldr r0, [r13,#0]      // r0 is a
ldr r1, [r13,#4]      // r1 is b
.label gcd2
cmp r0, r1            // compare a to b
beq endloop2
blt isless2
sub r0, r0, r1        // a -= b
bal gcd2
.label isless2
sub r1, r1, r0        // b -= a
bal gcd2
.label endloop2
str r0, [r13,#8]      // update finalanswer
.label end
bal end               // endless loop
```

#### Figure ISA-19. GCD while loop

## For Loop - Sum of int Array

This sample is a for loop that computes the sum of integers in an array. The array `ia` is a static array with 10 elements. The initial code has the numbers 1 through 10 in `ia`. The number of elements in ia is in the variable `size`. The sum is computed in the variable `sum`.

### C Code for Sum of int Array

```
int ia[] = {1,2,3,4,5,6,7,8,9,10};
int size = 10; // num elements in ia
int sum=0;
for (int i=0; i<size; i++) {
  sum += ia[i];
}
int finalanswer = sum;
```

### Charm Assembly Code for Sum of int Array

The static data section is at address 0x100, and the code is at address 0x200. Comments are placed to correlate the assembly code to the C code.

```
.data 0x100
.label ia
// int ia[] = {1,2,3,4,5,6,7,8,9,10};
1  //  0
2  //  4
3  //  8
4  //  c
5  // 10
6  // 14
7  // 18
8  // 1c
9  // 20
10 // 24
.label size
10 // 28, int size = 10;
.label sum
0  // 2c, int sum = 0;
.label i
0  // 30, int i = 0;
.label finalanswer1
0  // 34, int finalanswer1 = 0;
.label finalanswer2
0  // 38, int finalanswer2 = 0;
// code at 0x200
.text 0x200
.label code
ldr r0, size        // r0 is size        
mva r4, ia          // r4 has address of ia
.label addloop1
ldr r3, i           // r3 has i
cmp r3, r0          // cmp i to size
bge endloop1
shf r3, 2           // multiply i by 4 - 0 to 0, 1 to 4, 2 to 8
ldr r5, [r4, r3]    // put ia[i] in r5
ldr r2, sum         // r2 has sum
add r2, r2, r5      // add ia[i] to the accumulating sum
str r2, sum         // update sum
ldr r3, i           // r3 has i
mov r5, 1           // r5 has 1
add r3, r3, r5      // add 1 to i
str r3, i           // update i
bal addloop1        // continue looping until i > size
.label endloop1
ldr r2, sum         // r2 has sum
str r2, finalanswer1 // finalanswer1 = sum
// Second Loop - use r13 and offsets to access variables
mva r13, ia
mov r0, 0
str r0, [r13,#0x2c] // sum = 0; // prev loop modified
str r0, [r13,#0x30] // i = 0;   // prev loop modified
ldr r0, [r13,#0x28] // r0 is size        
ldr r2, [r13,#0x2c] // r2 is sum
ldr r3, [r13,#0x30] // r3 is i, counts from 1 to size
mov r6, 1           // r6 is 1 to increment i
mov r4, r13         // r4 has address of ia
.label addloop2
cmp r3, r0          // cmp i to size
bge endloop2
ldr r5, [r4],#4     // put ia[i] in r5, post increment r4
add r2, r2, r5      // add ia[i] to the accumulating sum
str r2, [r13,#0x2c] // update sum
add r3, r3, r6      // add 1 to i
str r3, [r13,#0x28] // update i
bal addloop2        // continue looping until i >= size
.label endloop2
str r2, [r13,#0x38] // finalanswer2 = sum;
.label end
bal end             // endless loop
```
#### Figure ISA-20. Sum Array for loop

