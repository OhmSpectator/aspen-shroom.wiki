###  14.02.2017, Thu ###
Jetson TK1 with u-boot starts at Secure State of Supervisor Mode (PL1).
`ID_PFR1 = 0x11011` - SE, VE are enabled

On executing SMC - the board hangs.

`MVBAR = 0x0`
Memory at `0x0` is filled with `e59ff3f8` (by firmware I guess)

###  13.02.2017, Fri ###
The issue, why my version of code jumping to MON mode doesn't work - I use addresses in vector table, not instructions.
A piece of pseudocode from ARM manual `BranchTo(MVBAR + offset)` means "jump to `MVBAR + offset`", not "take address stored at `MVBAR + offset` and jump to it".
So I should have a table of form:
```
.monitor_vector:
     .word 0
     .word 0
     b _smc_handler
     .word 0
     .word 0
     ...
```
### 16.01.2017, Mon ###
To implement a structure with code inside I should write it an asm files and link to main C. Why? Because `_smc_handler` from example above will be turned in some relative address at linkage stage, so I cannot hardcode it.
This way I have to have more manual control under build process. So I decided to get rid of u-boot build system and switch to a "clean" one.

The issues here:

- **What build tool to use?** The default answer for bare metal C projects is Make. But I'd like to use CMake. First of all because it's is understandable by my IDE - CLion. And in the same time it's quite near to Make (as I understand). May be later I'll have to move to some more complicated build system, something in python. But it will be so when I understand it's really necessary. Materials:
  - cmake-toolchains [TODO]
- **How to get `printf` function?** U-Boot brings it's own implementation of printing system. So in this case I should find a lib with another implementation or implement a minimal version by myself. Materials:
  - https://github.com/cjlano/tinyprintf/

And some extra questions I faced:
Can I use **toolchain** other than Linaro GCC? May be Clang? Several materials here:

- Cross-compilation using Clang [TODO]
- ARM Bare Metal Hello World: Comparing LLVM & ARM-GCC [TODO]

The first step here will be solving an issue with printing subsystem as it will affect build tools choosing and configuration. Let's begin with research of others bare metal projects printing subsystem. And U-Boot is the first.

### 17.01.2017, Tue ###
Created github repo for the first project (based on u-boot) - to share work between my laptop and working desktop. Named it wrist-crip (wrist is for "a part of ARM", crip is for crip =)).
Later will create a new repo for u-boot independent project (out of it's source tree). Plan to name it "AspenShroom". In russian it looks like "podosinovik" - "a mushroom that grows under (pod) an aspen (osina)". Osina is quite near to OS. So AspenShroom - is something that lives under OS =)

About printing subsystem. A colleague of mine recommended me to implement my own version of printf() primitive. According to him, it's a common practice in embedded world. But I'm not sure about that, as I keep in mind other boards, not only Jetson-TK1. So hardcode to specific addresses of serial device is not good idea from this point of view.

Also I pondered about `libc` implementation that should be used in my project. This implementation can provide it's version of `printf()`. What should I use? In previous work projects I dealt with `uLibc`. But there can be other alternatives. Found this comparison, look it later.

In any case a good idea here is to read some extra materials. This one is good enough, I guess: Building bare-metal ARM with GNU

Looked through the doc mentioned above. A big part of it - explanation of low level init, that is implemented in assembler. Also there are details about setting up C runtime (stacks setup). As I use u-boot - all the things are already done by it. Should keep it in mind.

Also I had an idea about printing system from my colleague: I hardly can use libc implementation of printf() as it very likely uses features like dynamic allocations and so on. It means it needs more complicated runtime environment than I have.

While I were looking through the doc - decided to find some extra materials about GNU assembler. Here you can find it:

- Using as - pdf made from online version of GNU as manual
- An Introduction to the GNU Assembler
- ARM GCC Inline Assembler Cookbook

### 18.01.2017, Wed ###
In the same paper I noticed that guys use another way for processor mode switching - direct write to CPSR.
MSR CPSR_c,#(SVC_MODE | I_BIT | F_BIT)
It doesn't follow to exception, PC rewriting, etc. It can be helpful in my case. It's because I need to switch to HYP mode just to fix several control registers.

And finally it's ok, I'm in mon mode!

But there were several issues:

After changing mode from SVC to MON (and all others) - registers switch happens (banking). So to continue my C code I have to save SP (and LR) register before switching to other mode, and restore after switching. So it looks like:
```
mov r1, sp
mov r2, lr
msr cpsr_c, r0
mov sp, r1
mov lr, r2
```
Test of `CPSR` register after the switch proves that the switch really happens. Now I can set `SCR.NS` to 1 and make all setups for HYP mode. E.g. I tested that I can read `HVBAR`. It's value is `0x00000000`, no surprises here.

But the same trick (direct `CPSR` fixing) doesn't work with switching to HYP mode. The reason is:
In Non-debug state, the only mechanisms for changing to HYP mode are:
— an exception taken from a Non-secure PL1 or PL0 mode
— an exception return from Secure Monitor mode.
So, executing HVC is the only option here.

The other thing I worry about: my code itself. It works. but not sure it's "optimal" and uses ARM asm best practices. I wish someone review it.

### 19.01.2017, Thu ###
Just an idea I go t in my head: try to use cross-compiling toolchain from my Mac OS laptop. In this case I can make (almost) all operations without Ubuntu VM. I guess it can be done with ___crosstools-ng___ (crosstool-ng.org).

But again, it's time to return to build system. To execute HVC I have to setup HVBAR and vector table. Therefore I have a separate files for assembler and C code.

But the last thing before "big build system switch" - let's try to run the same program in HYP mode. I mean set exception vector for HVC instruction just jump to the start of my program. It's possible via mov pc, #0x81000000 trick. This instruction doesn't contain any relative values, so can be hardcoded directly in C file.
Hm... No, it's not possible, cause `0x81000000` doesn't to imm16. =)

About printing system - good thread is here: http://forum.43oh.com/topic/1289-tiny-printf-c-version/. To be short - the only thing I should implement - `putc()`, function, that interacts with serial port.

### 20.01.2017, Fri ###
In any case for printing subsystem, I need serial driver for my board. So I think it's the next task for me.

Details about UART can be found in Tegra K1 (not Jetson!) TRM (technical reference manual). Thanks to my colleague again, previously I was looking in Jetson TK1 docs.  To be short - it's 16450/16550 UART.
I took UART-D base address (D is for 4, on my board Serial Port is marked with UART4). It is `0x70006300`. Offset for TX register I took from source code of other hypervisor, but it also can be found in Tegra TK1 TRM (it's `0x0`).
Tested with outputting one symbol and it works!

Nvidia forum thread for serial output discussion: https://devtalk.nvidia.com/default/topic/891287/jetson-tk1-uart-issues
Also a good overview of UART and serial output is here: Serial and UART Tutorial.

Jetson TK1 uses NS16550 compatible UART, so I can use driver for it.

### 23.01.2017, Mon ###
To complete the simplest printing subsystem I need function `tx_is_ready()` to use it before putting a char to the TX. I saw it in several serial drivers. So the next action - to understand what is it for.
Other hypervisor code uses UART_LSR_REG for that purposes. U-boot uses ```while ((serial_in(&com_port->lsr) & UART_LSR_THRE) == 0)``` for that.

Done! So, now I have `local_puts()`. But there were several issues (as usual).

- First - non-trivial reading of bytes. `(*(volatile uint8_t)address)`. I'd like to have some wrappers for that: `read8()`, `read16()`, etc.
- Second, and the main one - offset of `LSR` register in my board is `0x14` (as written in ___Tegra K1 TRM___), not `0x5` (as written in another hypervisor code or some internet articles). It took some time to understand that. RTFTRM!

Also I implemented a local version of `getc()`. It's quite similar to `putc()`, but uses `RDR` (ready for read) bit of `LSR` for `wait_ready_for_read()` function.

The next step is full featured `printf()`. Need it to print digital values for debug purpose (%08x) Found out that U-Boot uses Spare Time Labs version of `printf`. Also found a newer version - tinnyprintf (mentioned above).

And this step should be done out of U-Boot source tree.

### 24.01.2017, Tue ###
Moved files to a new directory. At the moment a have only 3 files:

- "main" file with test code
- tinnyprintf.c
- tinnyprintf.h

Later I'll separate main file into several (startup code, read/write wrappers, UART access, printing subsystem).
Goal now - is to compile thees 3 files.
I took output from u-boot make execution and should investigate it here: U-boot standalone complilation.

So, the first version is:
```
/home/ubuntu/projects/tegra-local/toolchain/gcc-linaro-5.3.1-2016.05-x86_64_arm-eabi/bin/arm-eabi-gcc -nostdinc -isystem /home/ubuntu/projects/tegra-local/toolchain/gcc-linaro-5.3.1-2016.05-x86_64_arm-eabi/lib/gcc/arm-eabi/5.3.1/include -fno-builtin -ffreestanding -Os -fno-stack-protector -fno-delete-null-pointer-checks -g -fno-toplevel-reorder -marm -mno-thumb-interwork -mabi=aapcs -mword-relocations -fno-pic -mno-unaligned-access -ffunction-sections -fdata-sections -fno-common -ffixed-r9 -pipe -march=armv7ve -c show_mode.c
```

On linkage: `__aeabi_uldivmod` undefined =( It's for `/` operation in C code.
This function can be found in U-Boot source tree: `arch/arm/lib/uldivmod.S`

So, float point arithmetic is necessary for `printf()` - for representing digits in strings (`/` and `%` operation). Other functions:

- `uidivmod` (`lib1funcs.S`)
- `__div0` (`div0.c`)
- ...

May be the simplest way here is to use hardfloat toolchain (I'm using soft float at the moment). The most complicated thing here: turning float coprocessor on. Hope, it's done with u-boot (and hope Tegra has it).
Tried hardfloat toolchain - the same situation at the moment. Look here: https://lists.linaro.org/pipermail/linaro-toolchain/2013-October/003782.html

### 25.01.2017, Wed ###
Tried hardfloat Linaro toolchain - nothing changes. Tried different compiling options for gcc - in any case I see call to `__aeabi_uldivmod` in `tinyprintf.o`.
Moreover - I found mention of this function in ___Run-time ABI for the ARM___ document.

Also found the symbol in my toolchain: arm-linux-gnueabihf/libc/usr/lib/libgcc.a. But it follows to other dependencies, so it's not a (full) decision.

Quote from gcc doc:

> GCC provides a low-level runtime library, libgcc.a or libgcc_s.so.1 on some platforms. GCC generates calls to routines in this library automatically, whenever it needs to perform some operation that is too complicated to emit inline code for.
> Most of the routines in libgcc handle arithmetic operations that the target processor cannot perform directly. This includes integer multiply and divide on some machines, and all floating-point and fixed-point operations on other machines. libgcc also includes routines for exception handling, and a handful of miscellaneous operations.


Another way! Turned off support of long type in printf - uldivmod gone away! It means that codegen issues is inherent only for long division operations. For integer division - everything is ok. -mhard-float works.
BTW, there is a bug in tinyprintf.c - at the moment the build is broken when PRINTF_LONG_SUPPRT is undefined. Commit the fix later.

And it's ok! The only issue - `printf()` doesn't add `\r` to `\n`.

So the final variant for working binary:

```
/home/ubuntu/projects/tegra/toolchain/gcc-linaro-5.3.1-2016.05-x86_64_arm-linux-gnueabihf/bin/arm-linux-gnueabihf-gcc -nostdinc -isystem /home/ubuntu/projects/tegra/toolchain/gcc-linaro-5.3.1-2016.05-x86_64_arm-linux-gnueabihf/lib/gcc/arm-linux-gnueabihf/5.3.1/include -isystem /home/ubuntu/projects/tegra/toolchain/gcc-linaro-5.3.1-2016.05-x86_64_arm-linux-gnueabihf/arm-linux-gnueabihf/libc/usr/include/ -fno-builtin -ffreestanding -Os -fno-stack-protector -fno-delete-null-pointer-checks -g -fno-toplevel-reorder -marm -mno-thumb-interwork -mabi=aapcs -mhard-float -mword-relocations -fno-pic -ffunction-sections -fdata-sections -fno-common -mno-unaligned-access -ffixed-r9 -pipe -march=armv7ve -c show_mode.c tinyprintf.c
```
```
/home/ubuntu/projects/tegra/toolchain/gcc-linaro-5.3.1-2016.05-x86_64_arm-linux-gnueabihf/bin/arm-linux-gnueabihf-ld.bfd -g -Ttext 0x81000000 -o show_mode -e show_mode show_mode.o tinyprintf.o
```
```
/home/ubuntu/projects/tegra/toolchain/gcc-linaro-5.3.1-2016.05-x86_64_arm-linux-gnueabihf/bin/arm-linux-gnueabihf-objcopy -O binary show_mode show_mode.bin
```
So, the next action - write s simple CMake and commit in a new repo.

### 26.01.2017, Thu ###
A lack of time today. So, not much info.
Found a newer version of `tinyprintf`. Can fork it. https://github.com/HansAnderson/tinyprintf

### 27.01.2017, Fri ###
Trying to build ARM tool chain for Mac OS whole the day. Okaaay, it's not so simple =(
Failed

### 28.01.2017, Wed ###
`IsSecure()` is True for MON mode regardless to `SCR.NS` bit. Hate it! It was the reason why my `hvc` was undefined in MON mode.
So I have to switch to some non-secure mode. Tried to switch to SVC or SYS mode, but can't do it via `CPSR` fix in case of `SCR.NS` is 1. Other methods don't work either.
I'm afraid that mode switching happens, but normal program execution is broken. Need hardware debugger.

### 29.01.2017, Thu ###
Tried a direct output to serial port after CPS instruction. It works! It means CPU doesn't hang or something. Issue in C runtime, I guess. Need to save/restore more banked registers?
Moreover - `getc()` call also works! looks like it's `printf()` specific error. Argument passing issues?
And `putc()` also works. So, it is not about argument passing.
Made reinit of tinyprintf system and now it works! Now it's worth to understand what was the issues. Addresses? Colleague give an advice to look at static global variables that are used in tinyprintf.
We have addresses `0x81010d84` and `0x81010d88` (or similar) for a static global variables. Looks like switching between secure and non-secure words changes either 1) mapping for the addresses 2) values of memory for these addresses.
The fact is: same address in different modes has different values. Regardless whether a variable static.. Interesting moment that memory value is change partially. Instead of `0xDEADBEEF` in most cases we have `0xDEADB**F`. Not sure  it's mappings issues. Somebody changes memory contents? Also return doesn't work. Investigate it later.
Colleague made a guess that it's a cache related issue.
Turned off D-cache and it works. The only interesting thing here: after any change to CP15 registers - execute ISB. I took it from ARM manual:
> Context changing operations include changing the Address Space Identifier (ASID), TLB maintenance operations, branch predictor maintenance operations, and all changes to the CP15 registers.

Oh... I should understand all that ISB, DSB, DMB.
Nooo. it still doesn't work. Caches are disabled but `init_print()` is still necessary.
I guess it is for different memory access types in secure and non-secure worlds. Should read B1.5 of ARM manual.

Tried to go further and enter HYP mode. And that's done! Just save `PC` before `HVC` and restore it on `_hvc_handler`.

But it's still better to understand non-secure world magic with global variables.

### 01.03.2017, Wed ###
Ok, it's time to return to my small project.

The main issue at the moment is that return from my app doesn't work after switch to non-sec world. Should investigate it.

### 02.03.2017, Thu ###
There are two possible reasons I can guess at the moment:

- Caches issues
- MMU issues

Regarding the second point. I know the facts that: 1)  MMU is turned on in my case; 2) Secure-state and non-secure state has different mappings.

Strange things are happening... According to `SCTLR`,  MMU is turned on in secure-state PL1 and turned off in non-secured PL1, In the same time secured version of `TTBR0` is showing to `0x0`, that looks very strange. How to check MMU enabling other ways?