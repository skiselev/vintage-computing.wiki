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

