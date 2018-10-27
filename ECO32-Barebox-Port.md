## ECO32 Barebox Port

This is the official ECO32 Barebox Port which in future will be used to boot the available Linux port from either the harddrive
or the SDcard available on the different fpga board.

Currently only one single board is support which is the generic board for the simulator

This port is currently under heavy development but is functional to date.

If you have any questions (or are eager to contribute to this project), don't hesitate to contact me by email to

Martin.Hofman@mni.thm.de

or join #eco32-linux on irc.quakenet.org

### Build an use Barebox for ECO32

In order to build and use the port download the source. For a more easy build environment define verious build variables first
```
export ARCH=eco32
export CROSS_COMPILE=<corss-compiler prefix>
```
Now from the top-level source directory barebox can be build with a simple
```
make defconfig
make
```
If you want to build a ready to go Barebox partition image that can be loaded by the original ECO32 stage 2 bootloader use
```
make barebox.pbootblk
```
If you want to use Barebox as an alternative stage 2 bootloader use
```
make barebox.mbootblk
```
instead

NOTE: The ECO32 tools currently don't support a stage 2 bootloader bigger than 16KB so Barebox can not be used as a stage 2
bootloader with this tools right now. I hope this will be changed in future since there is no reason to not have bigger ones.

Barebox uses the Linux Kernels Kconfig to configure features. If one needs to adjus the memory layout or load address for
Barebox one can easy do this with the known ways.

## ECO32
ECO32 is a simple, fast 32-bit processor that runs C code, currently
without floating point operations. We want to execute some flavour
of UNIX on it, so it has got two operating modes (kernel/user) and
a memory management unit (paging with TLB support). The processor
was first simulated at the instruction set level, then at the HDL
level, and has finally been implemented in an FPGA.

If you have any questions (or are eager to contribute to this
project), don't hesitate to contact the ECO32 team by email to

Hellwig.Geisse@mni.thm.de

or visit the project's github page at

http://www.github.com/hgeisse/eco32
