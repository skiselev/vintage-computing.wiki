# Intel 8086, Intel 8088, and NEC V20 Undocumented Behavior 

## MOV sreg,AX and POP sreg

### Background

Intel 8086/8088 CPUs use segment and offset to calculate the physical address. Therefore it takes two instructions to set the address: one instruction to load the segment register and another instruction to load the offset. When loading the stack address, this might result in a race condition if an interrupt occurs between loading SS and SP registers. In this case SS would be already set to the new value, while SP would still point to the old location. While processing the interrupt, the processor will save the return address and flags at that invalid location, potentially overwriting data or code

### Early Intel 8086/8088 CPUs

Intel 8086 and 8086 processors with "Intel '78" copyright, and with manufacturing date in 1981 or older exhibit the issue described below. If an interrupt occurs in between loading SS and SP, it will result in CPU using invalid location for the stack during the interrupt processing.

#### Workaround

* Disable interrupts before loading new segment address
* Disable NMIs. As name suggests, NMI cannot be disabled using a CPU instruction, but IBM PC provides a control register that can be used to disable NMIs

### Later Intel CPUs and CPUs of other manufacturers

The bug was fixed by disabling the interrupts for one instruction following the MOV sreg,AX or POP sreg. Intel CPUs without bug will normally have "Intel '78 '81" or "Intel '78 '83" copyright. It does not occur in NMOS 8086/8088 CPUs manufactured by other companies. The bug also does not occur on the CMOS versions - 80C88 and 80C86

### 80C88 and 80C86

There are (at least) two versions of 80C88 processors: OKI 80C88 and Harris 80C88.

It is interesting that Harris-designed 80C88 CPUs also disable interrupts following PUSH sreg instructions. It is not clear why they do that, but perhaps it is the bug was over-fixed, or it was easier to disable interrupts for all stack instructions that involve segment registers.

It appears that early Intel 80C88 have been manufactured by OKI, these processors normally have "JAPAN" written on them (as far as I know, Intel never had manufacturing facilities in Japan) and the DIP package looks identical to that of OKI 80C88, while newer Intel 80C88 have been manufactured by Intel using Harris design.

The Harris design was manufactured by Harris Semiconductor and Matra Harris Semiconductors SA (MHS) - a joint venture of Harris and Matra, a French technology group. In 1999 Harris Semiconductor spun off its semiconductor division as Intersil Corporation, and in 2017 Renesas, a Japanese company, acquired Intersil. As of today (January 2023), it appears that Renesas still manufactures some [80C88](https://www.renesas.com/us/en/products/space-harsh-environment/mil-std-883-products/mil-std-883-microprocessors-and-peripherals/80c88-cmos-8-bit16-bit-microprocessor) and [80C86](https://www.renesas.com/us/en/products/space-harsh-environment/mil-std-883-products/mil-std-883-microprocessors-and-peripherals/80c86-cmos-16-bit-microprocessor) variants.

### Detection:

The detection algorithm is based on the fact that newer (not buggy) processors disable interrupts after MOV sreg,AX and POP sreg registers, regardless of the sreg (not only for SS, but also for DS, ES, and CS):
* Set a temporary interrupt handler for INT 1
  * The interrupt handler gets the program's IP value (stored on the stack), and compares it with the address following the PUSH sreg and POP sreg instructions
  * If the IP value matches the address following POP sreg, the CPU is buggy Intel 8088 or Intel 80C88 
  * If the IP value never matches the address following PUSH sreg, the CPU is a Harris-designed 80C88
* Set the TF (trace flag), this will enable single-stepping
* Execute PUSH DS instruction (or PUSH ES)
* Execute POP DS instruction (or POP ES)
8088 BIOS implements this [algorithm](https://github.com/skiselev/8088_bios/blob/master/cpu.inc) as a part of the CPU detection routine
