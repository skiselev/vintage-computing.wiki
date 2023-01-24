# Intel 8086, Intel 8088, and NEC V20 Undocumented Behavior 

## MOV sreg,r/m16 and POP sreg

### Background

Intel 8086/8088 CPUs use segment and offset to calculate memory addresses. Therefore it takes two instructions to set the address: one instruction to load the segment register and another instruction to load the offset. When loading the stack address, this might result in a race condition if an interrupt occurs between loading SS and SP registers. In this case SS would be already set to the new value, while SP would still point to the old location. When processing the interrupt, the processor will save the return address and flags at that invalid location, potentially overwriting data or code

### Early Intel 8086/8088 CPUs

Intel 8086 and 8086 processors with "Intel '78" copyright, and with manufacturing date in 1981 or older exhibit the issue described above. If an interrupt occurs in between loading **SS** and **SP**, it will result in CPU using invalid location for the stack during the interrupt processing.

<img src="https://github.com/skiselev/vintage-computing/blob/main/images/8088/Intel_8088_1978.jpg" alt="Buggy Intel 8088 CPUs" height="400">

*Photo: A couple of buggy Intel 8088 CPUs*

#### Workaround

* Disable interrupts before loading new segment address
* Disable NMIs. As non-maskable interrupt name suggests, NMIs cannot be disabled using a CPU instruction. IBM PC and IBM XT have an NMI Mask Register at I/O port **0xA0**. Writing 0x00 to that register disables NMIs, writing 0x80, enables them

### Later Intel CPUs and CPUs of other manufacturers

The **MOV CS,r/m16** and **POP CS** bug was fixed in later 8088 CPUs. These CPUs disable interrupts for one instruction following the **MOV sreg,r/m16** or **POP sreg**. Intel CPUs without bug will normally have "Intel '78 '81" or "Intel '78 '83" copyright. This bug does not occur in NMOS 8086/8088 CPUs manufactured by other companies. The bug also does not occur in the CMOS versions - 80C88 and 80C86. Ken Shirriff wrote an interesting article [A bug fix in the 8086 microprocessor, revealed in the die's silicon](https://www.righto.com/2022/11/a-bug-fix-in-8086-microprocessor.html), about fixing this bug in the silicon

<img src="https://github.com/skiselev/vintage-computing/blob/main/images/8088/Intel_8088_1981-1983.jpg" alt="Intel 8088 CPUs without POP CS bug" height="400">

*Photo: Intel 8088 CPU made in 1983, 1984, and 1987 do not have MOV CS,r/m16 and POP CS bug*

### 80C88 and 80C86

There are (at least) two versions of 80C88 processors: OKI 80C88 and Harris 80C88.

It is interesting that Harris-designed 80C88 CPUs in addition to disabling interrupts following **POP sreg** also disable interrupts following **PUSH sreg** instructions. It is not clear why they do that, but perhaps it is the bug was over-fixed, or it was easier to disable interrupts for all stack instructions that involve segment registers.

It appears that early Intel 80C88 have been manufactured by OKI, these processors normally have "JAPAN" written on them (as far as I know, Intel never had semiconductor manufacturing facilities in Japan) and the DIP package looks identical to that of OKI 80C88, while newer Intel 80C88 have been manufactured by Intel using Harris design.

The Harris design was manufactured by Harris Semiconductor and Matra Harris Semiconductors SA (MHS) - a joint venture of Harris and Matra, a French technology group. In 1999 Harris Semiconductor spun off its semiconductor division as Intersil Corporation, and in 2017 Renesas, a Japanese company, acquired Intersil. As of today (January 2023), it appears that Renesas still manufactures some [80C88](https://www.renesas.com/us/en/products/space-harsh-environment/mil-std-883-products/mil-std-883-microprocessors-and-peripherals/80c88-cmos-8-bit16-bit-microprocessor) and [80C86](https://www.renesas.com/us/en/products/space-harsh-environment/mil-std-883-products/mil-std-883-microprocessors-and-peripherals/80c86-cmos-16-bit-microprocessor) variants.

<img src="https://github.com/skiselev/vintage-computing/blob/main/images/8088/Intel_80C88.jpg" alt="Intel 80C88 CPUs" height="400">

*Photo: Top: OKI-made Intel P80C88A-2 CPU; Bottom: Harris-designed Intel P80C88AL CPU*

### Detection:

The detection algorithm is based on the fact that newer (not buggy) processors disable interrupts after **MOV sreg,r/m16** and **POP sreg** registers, regardless of the **sreg** (not only for **SS**, but also for **DS**, **ES**, and **CS**):

* Set a temporary interrupt handler for **INT 1**
  * The interrupt handler gets the program's **IP** value (stored on the stack), and compares it with the addresses following the **PUSH sreg** and **POP sreg** instructions
  * If the **IP** value matches the address following **POP sreg**, the CPU is buggy Intel 8088 or Intel 80C88 
  * If the **IP** value never matches the address following **PUSH sreg**, the CPU is a Harris-designed 80C88
* Set the **TF** (trace flag), this will enable single-stepping
* Execute **PUSH DS** instruction (or **PUSH ES**)
* Execute **POP DS** instruction (or **POP ES**)
* Clear the **TF**

8088 BIOS implements this [algorithm](https://github.com/skiselev/8088_bios/blob/master/cpu.inc) as a part of the CPU detection routine

## AAD Instruction and NEC V20/V30

The documented opcode for **AAD** instruction is **0xD5 0x0A**, and it performs the **AL = AL * 0x0A + AH; AH = 0** operation. Note that value 0x0A in the opcode, used as a factor in the calculation. There is a behavior difference between 8086/8088 and NEC V20/V30 CPUs here:
* 8086/8088 CPUs use the value following the **0xD5** opcode as an argument. That is the instruction becomes **0xD5 imm8**, and the calculation performed is **AL = AL * imm8 + AH; AH = 0**
* NEC V20/V30 CPUs always use the factor of 0x0A in the calculation, regardless of the value after **0xD5** opcode

This difference in behavior can be used to distinguish between 8086/8088 and NEC V20/V30 CPUs

Interestingly enough, **AAM**, another similar instruction that has an implicit argument (opcode **0xD4 0x0A**), does use the argument on both 8086/8088 and NEC V20/V30 CPUs

<img src="https://github.com/skiselev/vintage-computing/blob/main/images/8088/NEC_V20.jpg" alt="NEC V20 CPUs" height="400">

*Photo: NEC V20 CPUs, it is likely that the bottom one is relabeled, 1998 date code seems to be too new for a V20*

## REP flag and MUL/DIV instructions

This quirk is documented in the [Reenigne blog](https://www.reenigne.org/blog/8086-microcode-disassembled/). It appears that 8086/8088 CPUs use the same internal one-bit flag (the **F1** flag) to indicate that the instruction has a **REP**/**REPNE** prefix, and to indicate that the product of the multiplication (for **MUL**/**IMUL** instructions) or the quotient of the division (for **IDIV** instruction) should be negated, e.g., when only one of the inputs is negative.
This results in an interesting behavior, where using a **REP** or **REPNE** prefix prior to a **MUL**, **IMUL**, or **DIV** instruction will result in the output being negated.
I've tested this behavior on a variety of 8088 CPUs, and they all exhibit this behavior, including CMOS 80C88 CPUs. It is interesting that NEC V20 does not exhibit his behavior, so it might be used as another way to distinguish between 8086/8088 and NEC V20/V30 CPUs

## REP Prefix, Segment Override Prefix, and Interrupts

In some documentation, it stated that there is a difference in behavior between 8086/8088 and 80C86/80C88 when an interrupt occurs while executing a string instruction with both **REP** and segment override prefixes. It is claimed that following the return from the interrupt, 80C88/80C86 will resume the string instruction, while 8086/8088 won't. My testing shows that both CPU types do not resume string instructions after an interrupt. It is likely a bug (or a corner case).

Therefore, I would recommend:
* Not to use segment overrides with string instructions and **REP**/**REPNE** prefixes
* Disable the interrupts. Note that this can have a side effect of missing timer and other interrupts for long string instructions;
* Or check that **CX** is indeed zero after the instruction completes and rerun it if necessary

Note that NEC V20/V30 and later Intel (80186+) CPUs correctly resume the string instructions in this case

## POP CS and MOV CS,r/m16

**POP CS**, opcode 0x0F, and **MOV CS,r/m16**, **opcode 0x8E mod:001:r/m** are executed correctly by all 8086/8088, 80C86/80C88, and NEC V20/V30 CPUs. And correctly means that they actually modify the **CS** register, which results in a jump. Newer CPUs (80186+) generate invalid opcode exception (exception 6), or use 0x0F as a prefix for new instructions.

Harald Feldmann's [86BUGS](https://feldmann.home.xs4all.nl/86bugs.htm) list incorrectly states that CMOS 80C86/80C88 CPUs ignore these instructions, but that is not the case.

## SALC Instruction

SALC instruction (opcode 0xD6) always existed in Intel x86 CPUs, but never was documented. The function of this instruction is to extend the carry flag **CF** to **AL** register. That is:

* if CF == 1 then AL = 0xFF
* else AL == 0x00

NEC V20/V30 CPUs do not implement this instruction. Instead, opcode 0xD6 is an alias for the XLAT instruction (opcode 0xD7)

## 2-byte PUSH and POP Instructions

Intel 8086/8088 instruction set includes two encodings for **PUSH reg** and **POP reg** instructions:

1. A single byte encoding: **PUSH reg** with opcodes **0x70** to **0x77** and **POP reg** with opcodes **0x78** to **0x7F**
2. A two bytes encoding: **PUSH reg** with opcodes **0xFF 0xF0** to **0xFF 0xF7** and **POP reg** with opcodes **0x8F 0xC0** to **0x8F 0xC7**

The first encoding, is there likely to minimize the code size by using only one byte for frequently used instructions. The second encoding is likely a side effect of having more generic **PUSH r/m16** and **POP r/m16** versions of the instructions.

It is interesting that while NEC V20/V30 CPUs do implement the two-byte version of **PUSH reg** instructions, they **do not** implement the two-byte version of **POP reg** instructions

## Soviet KM1810VM88/KR1810VM88

My tests show that Soviet KM1810VM88 and KR1810VM88 CPUs behave exactly the same as Intel 8088 '78 '81 (without POP CS bug).

<img src="https://github.com/skiselev/vintage-computing/blob/main/images/8088/Soviet-KM1810VM88-KR1810VM88.jpg" alt="Soviet KM1810VM88 and KR1810VM88 CPUs" height="400">

*Photo: Top and middle: Soviet KM1810VM88 CPUs (ceramic package), bottom: Soviet KR1810VM88 CPU (plastic package)*

## References

* [8086 microcode disassembled](https://www.reenigne.org/blog/8086-microcode-disassembled/), Andrew Jenner, 2020, Reenigne blog
* [A bug fix in the 8086 microprocessor, revealed in the die's silicon](https://www.righto.com/2022/11/a-bug-fix-in-8086-microprocessor.html), Ken Shirriff, 2022, Ken Shirriff's blog
* [Undocumented 8086 Opcodes](http://www.os2museum.com/wp/undocumented-8086-opcodes/),Michal Necasek, 2012, OS/2 Museum
* [86BUGS](https://feldmann.home.xs4all.nl/86bugs.htm), Harald Feldmann, 1994. There is an unzipped version [here](http://textfiles.com/programming/86bugs.lst)
* [Undocumented Instructions on Intel 8088 and NEC V20](https://forum.vcfed.org/index.php?threads/undocumented-instructions-on-intel-8088-and-nec-v20.36551/), Sergey Kiselev and others, 2013. My older post on VCFed.org forum (todo, copy findings here)
* [NEC V20/V30 Bug](http://www.textfiles.com/hamradio/v20_bug.txt)
