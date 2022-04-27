# MSX Memory Management

## Introduction

MSX computers are based on Zilog Z80 CPU that has 64 KiB address space. MSX standard uses several mechanisms to extend available memory, for example using cartridges, and to increase the available memory space beyond 64 KiB

## Pages

MSX computers divide Z80 CPU 64 KiB address space into four 16 KiB pages:
* Page 0: 0000h - 3FFFh (first 16 KiB) - Note that the hardware interrupt (RST 38h) handler resides in this space.
* Page 1: 4000h - 7FFFh (second 16 KiB)
* Page 2: 8000h - 0BFFFh (third 16 KiB)
* Page 3: 0C000h - 0FFFFh (last 16 KiB) - Note that the MSX BIOS system variables reside in this space

## Slots

Slots is an internal mechanism implemented on the main board of all MSX computers. Each slot has a 64 KiB address space, divided into four 16 KiB pages. Note that 
The slot mechanism selects a page from a slot, and maps it to the corresponding page of the Z80 CPU. For example, it can select page 1 of slot 0 into page 

 Note that slots here are not the same as cartridge slots (more on that below)

Each slot has a 64 KiB address space

The slot mechanism maps each one of the [pages](#pages) to the corresponding page in one of the slots. For example, when slot 2 is selected for page 1, and CPU accesses memory in that page, that is addresses 4000h-7FFFh, it will access the addresses 4000h-7FFFh in slot 2.

MSX has 4 primary slots: 0 to 3. Each primary slot can be expanded to have 4 sub slots. Therefore, theoretically if all primary slots are expanded, an MSX can have 16 slots.

The primary slots mapping is controlled using I/O register at 0xA8, where bits 1-0 select the slot for page 0, bits 3-2 select slot for page 1, bits 5-4 select slot for page 2, and bits 7-6 select slot for page 3

The sub slot mapping is controlled using memory mapped register at 0FFFFh. Note that the page 3 of the corresponding primary slot is mapped to the CPU space first.

## Slots Allocation

* Slots 0 and 3 are normally used by the main board.
* Slot 0 contains Main ROM and BASIC interpreter at 0000h-7FFFh (that is two first pages) and MSX2+ machines have MSX logo at 8000h-0BFFFh
* Slots 1 and 2 are normally used by the cartridge slots. When they are selected and addressed, system activates the /SLTSL signal of the corresponding cartridge slot. The cartridge slot can be expanded, have a memory mapper, or both. In fact there are "MSX slot expanders" that plug into a cartridge slot, and expand that slot, offering 4 cartridge slots.
* Slot 3 is frequently expanded in MSX2, although, it does not necessarily has to be slot 3, some machines expand slot 0. Many MSX1 computers do not expand slot 3, and would simply have a 64 KiB of RAM there. Using Omega Home Computer as an MSX2 example, slot 3 is expanded as follows:
  * Slot 3-0 contains 16 KiB Sub ROM - that is the ROM that supports extended functionality for MSX2/MSX2+
  * Slot 3-2 contains RAM memory mapper (more in this below)
  * Slots 3-1 and 3-3 are mapped to the Flash ROM, and can be used for future extensions (e.g., for a Disk ROM).

