# DOS DEBUG

## Saving Code to COM File

### Specify the length of the file in BX:CX registers
    -r BX
    BX 0000
    : 0000
    -r CX
    CX 0000
    : 001D
    -

### Set file name

    -n A:\TESTFILE.COM
    -

### Write file

    -w
    Writing 0001D bytes
    -

## Saving VGA BIOS ROM

### Copy VGA BIOS ROM to the Conventional Memory Area

VGA BIOS ROM extension is typically located at 0xC0000 and has a length of 32 KiB or 0x8000 bytes in hexadecimal

    -m C000:0 8000 0100
    -
 
### Specify the length of the file in BX:CX registers

VGA BIOS ROM extension size is typically 32 KiB or 0x8000 bytes in hexadecimal

    -r BX
    BX 0000
    : 0000
    -r CX
    CX 0000
    : 8000
    -

### Set file name

    -n A:\VGABIOS.BIN
    -

### Write file

    -w
    Writing 08000 bytes
    -

## Run Control

### Step into a subroutine (**t**race)

**t** command single steps the code, going into CALL and INT instructions. It prints the register content and the next instruction after each step

    -t

### Step over a subroutine (**p**roceed)

**p** command single steps the code, going over CALL and INT instructions. It prints the register content and the next instruction after each step

    -p

### Run the code (**g**o)

**g[=<start_address>] [end_address]** command runs the code. It has two optional parameters: <start_address> - specifies the address to start running from; <end_address> - specifies the address to stop running. DEBUG will place a temporary breakpoint there

    -g=100 120

