## chaos.s

chaos.s is an OS that manages processes and provides services for the processes to call.


### chaos.s Memory Map

Chemu has 64K bytes of memory with addresses `0x0000` to `0xffff`. When running `chaos.s`, the memory is allocated as follows.



* **User** programs and processes are located between `0x0000` to `0x7fff`.	
* **chaos.s** is located between `0x8000` to `0xffff`.
* **Interrupt Vector Table** is at `0xff00`. `chaos.s` interrupt vector table is the following.

    ```
    0xff00: mva pc, do_ker
    0xff04: mva pc, do_tmr
    ```


* **<code>os_stack</code></strong> is initially located at <code>0xcf00</code>
* The data structures for processes (<code>struct proc)</code>, kernel stacks (<code>kstack</code>), and user mode stacks (<code>ustack</code>) are allocated in triples. For example, <code>0xef00</code>, <code>0xc000</code>, and <code>0x6000</code> are the addresses of <code>struct proc</code> for process 0, the kernel stack for process 0, and the user mode stack for process 0.
* <strong>Process Table</strong> (<code>ptable</code>) - the table of processes is located at address <code>0xef00</code>. Each <code>struct proc</code> in <code>ptable</code> is 64 (0x40) bytes. The <code>ptable</code> can contain a maximum of 8 processes.

    ```
        00 uint pid - process id
        04 uint state - UNUSED->0, EMBRYO->1,
           RUNNABLE->2, RUNNING->3, SLEEPING->4
        08 uint startaddr - of program

    12 uint size in bytes
    16 char *ustack - user stack
    20 char *kstack - kernel stack
    24 struct context *context - proc's registers
            28 struct trapframe *tf - proc's trapfr
            32 struct proc *parent - proc's parent 
        36 void *chan - sleep on, UNUSED now
    40 uint killed - UNUSED as of now
    44 struct pde_t *pgdir - UNUSED as of now
    48 char[16] name

    ```



* The `struct proc` entries in the **<code>ptable</code></strong> are at addresses<code>: 0xef00</code>, <code>0xef40</code>, <code>0xef80</code>, <code>0xefc0</code>, <code>0xf000</code>, <code>0xf040</code>, <code>0xf080</code>, <code>0xf0c0</code>, 
* Each process has a user stack and a kernel stack. <strong>Kernel Stacks</strong> are 256 (<code>0x100</code>) bytes. They are allocated starting at <code>0xc000</code>. We have a total of 8 kernel stacks - one for each process. The <strong><code>kstack</code></strong> addresses are <code>0xc000</code>, <code>0xc100</code>, <code>0xc200</code>, <code>0xc300</code>, <code>0xc400</code>, <code>0xc500</code>, <code>0xc600</code>, <code>0xc700.</code> A kernel stack is used when either a synchronous <code>ker</code> instruction interrupt or an asynchronous timer interrupt occurs. The kernel stack contains the trapframe, the process’s context, and any function calls in <code>chaos.s</code> the processes the interrupt. The following diagram shows the layout of the <code>kstack</code> for process 0.

[[images/kstack.jpg|kstack]]

* Each process has a user stack and a kernel stack. **User stacks** are 256 (`0x100`) bytes. They are allocated starting at `0x6000`. The **<code>ustack</code></strong> addresses are <code>0x6000</code>, <code>0x6100</code>, <code>0x6200</code>, <code>0x6300</code>, <code>0x6400</code>, <code>0x6500</code>, <code>0x6600</code>, <code>0x6700</code>
* The variable <strong><code>curr_proc</code></strong> is located at address <code>0xdf00</code>. <strong><code>curr_proc</code></strong> has the address of <code>struct proc</code> in <code>ptable</code> of currently executing proc
* During a context switch, three contexts are involved. The context of the currently executing process, the context of the chaos.s scheduler, and the context of the newly selected process. The scheduler’s context is contained in the data structure <strong><code>sched_context</code></strong>, which is located at address <code>0xdf04</code>, which has the address of the end of the scheduler's context. The following shows the relationship of the address <code>0xdf04</code> and the scheduler’s context.

    ```
    0xdf04: 0xdf48 
    0xdf08: r0 of scheduler
    0xdf0c: r1 of scheduler
    …
    0xdf44: r15 of scheduler
    0xdf48: Just beyond the scheduler's context

    ```
### chaos.s Use of Charm’s Modes

The Charm CPU has two modes - user and OS. The OS mode has a kernel mode and an interrupt mode.

* user mode - user programs run in user mode
* kernel mode - the OS runs in kernel mode when a user process issues a `ker` instruction.
* interrupt mode - the OS runs in interrupt mode when a timer interrupt occurs.

### Charm ISA Kernel Regs

Charm ISA provides 16 kernel regs, which are `kr0`, `kr1`, …, `kr15`. Several of the kernel regs have special purposes, and are populated when the CPU transitions from user to kernel mode and from user to interrupt mode.

* `kr0` - `cpsr`, a copy of cpsr
* `kr1` - `kpsr` - kernel status reg
* `kr2` - `kr13` - kernel stack pointer
* `kr3` - `kr14` - kernel link reg
* `kr4` - `ipsr` - interrupt status reg
* `kr5` - `ir13` - interrupt stack pointer
* `kr6` - `ir14` - interrupt link reg

### Charm ISA `mkd` and `mks` Instructions

There are two move instructions to move between regular regs and kernel regs. `mkd` has a kernel reg as a destination. `mkd` moves a regular reg into a kernel reg. `mks` has a kernel reg as a source. `mks` moves a kernel reg into a regular reg. At this time the instructions are somewhat awkward to use because the assembler does not recognize symbols such as `kr0` and `kpsr`. You must use `r2` as the symbol for `kr2`. When you use `r2` as the symbol in the instruction, you are really accessing `kr13`. The following show sample `mkd` and `mks` instructions.

* `mkd r6, r14` - This moves regular reg `r14` into kernel reg `kr6`, which is `ir14`. Ideally, it would be nice to program this as `mkd ir14, r14`
* `mks r14, r10` - This moves kernel reg `kr10`, which is a scratch reg, into regular reg `r14`.

### Charm ISA Interrupt Structure

There are two interrupts: a synchronous user to kernel mode interrupt and an asynchronous timer interrupt. When a user program issues the `ker` instruction, a synchronous user to kernel mode interrupt occurs. Currently, you can enter the `tmr` command in `chemu`, which causes an asynchronous timer interrupt. The interrupts are processed by the interrupt vector table, which is located at address `0xff00`. See interrupt vector table in the Memory Map section. The following happens on an interrupt.

* Sets correct mode and previous mode in `cpsr` and disables interrupts
* Stores address of `pc` at time of interrupt in `&lt;k/i>r14`. This is the return from the interrupt address.
* Swaps `cpsr` with `&lt;k/i>psr` and continue using `cpsr`
* Swaps `r13` with `&lt;k/i>r13`.
* Executes instruction at interrupt vector table.

The return from interrupt instruction.  `rfi N` - N = 0, return form kernel, N = 1, return from timer

* Restores `cpsr` from `&lt;k/i>psr`
* Swaps `r13` with `&lt;k/i>r13`.
* Restores `pc` from `&lt;k/i>r14`.

### chaos.s Bootstrap Flow

Using the `-m` option on `chemun` causes the OS to be loaded after loading the user program.

```
$ chemun -m little2.o
```

The `little2.s` file contains code for three processes: `gusty`, `lauren`, and `matt`. The code for `gusty` is located at address `0x300`, the code for `lauren` is at address `0x500`., and the code for `matt` is at address `0x700`. The procs loop doing nothing much.

The OS code begins at address `0x8000`.

1. Establish the interrupt vector table. The `mva` `pc`, `do_tmr` and `mva` `pc`, `do_ker` instructions are created dynamically.
2. Set `r13` to `os_stack`
3. Set `kr13` and `ir13` to be `os_stack`
4. Call `allocproc` to allocate proc `gusty`.
5. Call `allocproc` to allocate proc `lauren`.
6. Call `allocproc` to allocate proc `matt`.
7. Call `schedule`, which is a continuous loop looking for ready procs.

### Chemu Timer Interrupt Flow

The `chemu` `tmr` command is used to generate a timer interrupt. The system is idle in user mode with either proc `gusty` or `lauren` running. The `tmr` command sets the `pc` to be `0xff04`, the address of the `mva pc, do_tmr` instruction. The `tmr` command also sets the mode to be interrupt mode. The next execution begins in interrupt mode. The flow is the following.

```
   tmr rupt → do_tmr → trap → yield → sched → swtch → schedule → swtch → rfi

```

1. **<code>do_tmr</code></strong> - creates the trapframe. This is done on the <code>kstack</code> of the proc that was executing.
2. <strong><code>trap</code></strong> - the trapframe address is in r0. <code>trap</code> can process various traps as indicated by <code>tf->trapno</code>. A <code>trapno</code> of <code>0x80</code> is a timer interrupt trap. 
    1. If no <code>curr_proc</code> or <code>curr_proc</code> is not running, then simply return from trap. This is the case when there are no procs. The return will go back to the <code>scheduler</code>.
    2. When there is a <code>curr_proc</code>, call <code>yield</code>.
3. <strong><code>yield</code></strong> - set the state of <code>curr_proc</code> to ready and call <code>sched</code>. Note that <code>yield</code> is a system call, where a proc can yield its timeslice and return to the ready state. What is happening in this sequence is the timer interrupt causes the currently executing proc to yield its timeslice.
4. <strong><code>sched</code></strong> - performs a context switch from the <code>curr_proc</code> to the scheduler (i.e., <code>schedule</code>). This is done by calling <code>swtch</code>. The parameters to <code>swtch</code> are the address of the address of the <code>curr_proc's</code> context in <code>r0</code>, and the address of the scheduler’s context in <code>r1</code>. Note <code>r0</code> is a double pointer.
5. <strong><code>swtch</code></strong> - The context consists of the registers. <strong><code>swtch</code></strong> is a low-level function that saves one context and restores another. The saved context is pushed on the stack. Register <code>r0</code> has the address of where to store the start address of the saved context. Register <code>r1</code>, has the address of the context to be restored. This call switches from the user proc’s context to the scheduler’s context.
6. <strong><code>schedule</code></strong> - the scheduler must select another proc to run from the ready queue. Once a proc has been selected, the scheduler calls <code>swtch</code> to switch from its context to the context of the selected proc.

[[images/contextswitch.jpg|Context Switch]]

### 

[[images/contextswitchsaverestore.jpg|Context Switch Save and Restore]]

The following are `chaos.s` functions and a brief description. Many have been described on the previous pages.

* `os_init` - chaos.s begins executing at `os_init`. `os_init` is a low level function that must be done in assembly code.
* `do_tmr` - Entry point for timer interrupts. The second entry of the interrupt vector table moves the address of `do_tmr` to the `pc`. do_tmr is a low level function that must be done in assembly code.
* `do_ker` - Entry point for kernel mode interrupts. The first entry of the interrupt vector table moves the address of `do_ker` to the `pc`.
* `swtch` - Low level context switch function that must be done in assembly code.
* `trap` - After `do_tmr` has performed the assembly level necessary to process an interrupt, `do_tmr` calls `trap`. The function `trap` can be written in C.
* `yield` - The Linux API function that allows a process to yield its time slice - i.e., stop executing, put itself in the ready queue, and return to the scheduler. As described previously, trap calls yield. The function yield can be written in C.
* `sched` - The function called from `yield` that is responsible for performing a context switch from the curr_proc to the scheduler. The function sched can be written in C.
* `schedule` - The chaos.s scheduler. Currently implements a round-robin scheduler. `os_init` calls `schedule`. `schedule` is in a continuous loop looking for ready procs. Once a ready proc is found, `schedule` calls `swtch` to perform a context switch from the scheduler to the selected proc. The function `schedule` can be written in C.
* `strcpy` - An implementation of the C `strcpy` function. `strcpy` is called from `allocproc`. The function `strcpy` can be written in C.
* `allocproc` - Currently `allocproc` is called from `os_init`. `allocproc` looks through the `ptable` for an unused proc. `allocproc` establishes various attributes such as `pid`, `state`, `kstack`, `ustack`, `context`, etc. In the Linux API, user procs call `fork` to make a copy of themselves. The chaos.s `fork` calls `allocproc` and then makes a copy of itself on the allocated proc. The function `allocproc` can be written in C.
* `forkret` and `trapret` - These are not really functions, but they are used by `allocproc` to get processes initially running. `allocproc` sets r14 and r15 in the context of the newly created proc to be `trapret` and `forkret` respectively. When the proc is initially started, the pc is loaded with `forkret`, which immediately does a return - simply a mov r15,r14. This returns to `trapret` (whose address is in the context r14 slot). `trapret` restores the regs from the trapframe and does an rfi to get the proc running. `allocproc` created the initial trapframe. `forkret` can be written in C. `trapret` must be written in assembly.

### allocproc - inputs: r0: index, r1: proc’s start address, r2: address of proc’s name

* Allocates a triple: (1) `proc` struct, (2) `kstack`, and (3) `ustack`. `r0` has an index, which is used to allocate the triple. For example, index 1 gets: `proc`: `0xef00`, `kstack`: `0xc000`, `ustack`: `0x6000`
* The `proc` struct is initialized to point to its `kstack` and `ustack`. 
* The proc’s trapframe and context are allocated on the `kstack`. See diagram in Memory Map
* The `tf->start_address` is set to the proc’s start address, `tf->cpsr` is set to `2` ( OS loaded), and `tf->usp` is set to the user stack pointer.
* The `context->pc` is set to `forkret` and the `context->lr` is set to `trapret`. When the initial context switch is performed, the `lr` is set to `trapret` and the `pc` is set to `forkret`. `forkret` simply does a  \
`mov` `r15,` `r14`, which sets the `pc` to the address of `trapret`.
* `trapret` puts user mode `sp` into `ir13`, restores regs `r0` to `r12` from trapframe, puts `tf->start_address` into `ir14`, and puts `cpsr` into `ipsr` 
* `trapret` then issues an `rfi 1` instruction.
