# Sample chaos.s Session

This section shows running processes located in `little2.s` using `chaos.s`. The file `little2.s` contains three identical processes - `gusty`, `lauren`, and `matt`. Each process copies a string of the process name onto their stack, prints the name, and then loops incrementing a counter in register 2, which is stored in a stack variable. The processes’ start addresses are `gusty` - 0x300, `lauren` - 0x500, and `matt` - 0x700.

`chaos.s` allocates three procs during its initialization by calling `allocproc` three times. The code for this allocation is the following.

```
mov r0, 0               // index of proc for ptable, kstack, ustack
mva r1, 0x0300          // start address of gusty proc's code - see little.s
mva r2, 0xef30          // address of proc name (gusty) in ptable[0]
blr allocproc               
mov r0, 1               // index of proc for ptable, kstack, ustack
mva r1, 0x0500          // start address of lauren proc's code - see little.s
mva r2, 0xef70          // address of proc name (lauren) in ptable[1]
blr allocproc               
mov r0, 2               // index of proc for ptable, kstack, ustack
mva r1, 0x0700          // start address of matt proc's code - see little.s
mva r2, 0xefb0           // address of proc name (matt) in ptable[2]
blr allocproc
```

Following `chaos.s` initialization, the scheduler will perform a context switch from itself to `gusty` proc. When running this sample session, we set a breakpoint on `gusty` and enter `run`. The `ps` command shows the procs and states. The `ps gusty` command shows the `gusty` proc, its stacks, context, trapframe, and PC.

```
% chemut -m little2.o
chemu % b gusty
chemu % run
chemu % run
chemu % ps
PID             Name State
  1            gusty run  
  2           lauren rdy  
  3             matt rdy
chemu % ps gusty
PID             Name State Ustk Kstk Cont TrFr   PC
  1            gusty run   6100 c100 c070 c0b0  300
```

When you enter a tmr command and show the regs, you see the PC has changed to the address of the interrupt vector associated with the timer interrupt. You also see that the former PC value (0x300) has been saved in ir14. We can set a breakpoint on `lauren` and `run`. The OS will perform a context switch from `gusty` to the `scheduler` to `lauren`, and will stop at the breakpoint. The `ps` command shows the `gusty` is ready and `lauren` is running. Notice we had to enter the run command two times. This is because the default is for `run` to stop after executing 500 instructions. Stopping is handy in case you have a bug in your program and it executes an “infinite” loop. 

```
chemu % tmr
chemu % regs
Regs.
r0 :00000000 r1 :00000000 r2 :00000000 r3 :00000000
r4 :00000000 r5 :00000000 r6 :00000000 r7 :00000000
r8 :00000000 r9 :00000000 r10:00000000 r11:00000000
r12:00000000 r13:0000c100 r14:00000000 r15:0000ff04
cpsr:02000002 Z: 0, N: 0, C: 0, V: 0, U: 0, OS: 1
addr: 0xffff, before: 0xffffffff, after: 0xffffffff
ksr:02000002 k13:00000000 k14:0000c100 psr:00000000
isr:08000002 i13:00006100 i14:00000300  k7:00000000
chemu % b lauren
chemu % run
Executed 500 instrs: pc: 0x000083b8, inst: 0x16ed0004
chemu % run
breakpoint: 0x00000500
chemu % ps
PID             Name State
  1            gusty rdy  
  2           lauren run  
  3             matt rdy 
```

We can use the slow motion commands to (1) execute user code in slow motion and (2) have Chemu automatically generate a timer interrupt after a specific number of user mode instructions have been executed. The `st 1000` command causes the `run` command to stop after executing 1000 instructions. The command `smu` turns slow motion on for user mode only. This means the user mode code will execute one instruction per second. When the CPU is in kernel or interrupt mode, slow motion is turned off. The `smt` command turns on the automatic generation of timer interrupts. By default, a timer interrupt is generated after 10 instructions. The `smt 5` instruction causes a timer interrupt to be generated every 5 instructions. The `sm` command shows the slow motion parameters. In this case, we have slow motion in user mode only and a timer interrupt is generated after executing 5 user mode instructions. The sm 500 executes 500 instructions in slow motion. It displays an execution history of the OS as the context switches occur. In this case for 500 instructions we get 3 timer interrupts. The first timer interrupt performs a context switch from `gusty` to `lauren`, the second timer interrupt performs a context switch from `lauren` to `matt`. The third timer interrupt is in the act of performing a context switch from `matt` to `gusty` when the 500th instruction is executed. The `ps` command shows the `matt` is still in the run state. We can set a breakpoint at `loop_gusty` and `run` to finish the context switch.

```
chemu % st 1000
chemu % smu
chemu % smt 5
chemu % sm
smu, timer: 1, period: 5
chemu % sm 500
Timer Interrupt Handler
Current Proc Yields to sched
In function sched
Context Switch: to Scheduler
Scheduler Selects Next Proc
Proc Selected: lauren
Context Switch: to Proc
Restore Proc Regs - Ready to return to Proc
Return to selected Proc

Timer Interrupt Handler
Current Proc Yields to sched
In function sched
Context Switch: to Scheduler
Scheduler Selects Next Proc
Proc Selected: matt
Context Switch: to Proc
Restore Proc Regs - Ready to return to Proc
Return to selected Proc

Timer Interrupt Handler
Current Proc Yields to sched

chemu % ps
PID             Name State
  1            gusty rdy  
  2           lauren rdy  
  3             matt run 
chemu % b loop_gusty
chemu % run
chemu % ps
PID             Name State
  1            gusty run  
  2           lauren rdy  
  3             matt rdy
```
