Welcome to the am9511 wiki!

Bugs - SMUL SMUU DMUL DMUU are being fixed to match chip results (July 13).

This is the first project in which I am exposing my development process, and using github for version control. The reason for this is
that I lost my Thinkpad T440 on June 11, 2021, to a SSD failure. I then restored my work to my backup laptop, and continued. I decided
to use github as a "backup of the backup" -- better, as a part of the development process.

am9511 is be an emulator for the AMD AM9511 chip, suitable for inclusion into system emulators like z80pack, RunCPM and zxcc.
Eventually, I want the emulator on my Altair-Duino.

The target is full functionality, with accurate integer behavior, and acceptable float behavior. Acceptable means that the float
results of the standard C library are allowed, but ranges are limited to the AM9511 device.

Test suites will allow the comparison of the actual chip in running hardware to the emulator.

The AM9511 is chosen as the initial target, as opposed to the AM9512 (which is an "easier" target). The AM9511 supports hardware
16 bit and 32 bit integer arithmetic, which the 8080 and Z80 lack (the Z180 does have integer multiply). As the Altair used the
8080 (and, sometimes, Z80 if upgraded) chip, this appears to be the "correct" target as the AM9511 would offer the 8080 and Z80
user the integer arithmetic the process lacked, and 32 bit floats.

There is a floating point format conversion part (floatcnv) that will be "repurposed" to allow the use of the AM9511 chip with
Microsoft FORTRAN-80, MBASIC, HI-TECH C, and Borland TURBO Modula2 and Pascal. There have been libraries published and sold
for FORTRAN-80 that do this, but they appear "lost to history". floatcnv.c supports Microsoft 32 bit floating format, and the
FORTRAN-80 manual has all functions described. Walter Cirsovius had dis-assembled Microsoft MBASIC 5.21, and Turbo Pascal 3. We
can use his work to patch these software packages. Note that Borland 6 byte float format is not supported by floatcnv (yet),
and that will need to be added.

Also, PASCAL MT+ supports the AM9511.

As of June 26, 2021, all functions are tested with the exception of MUUD (multiply double upper). Now to implement the enhanced
functions (SQRT, etc.). June 27, 2021 am9511 is feature complete. Integrated into zxcc, and working with MBASIC.

To get in contact with me -- my email address is fred_weigel@hotmail.com
