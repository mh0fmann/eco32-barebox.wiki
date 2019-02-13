This is the official ECO32 Barebox Port which in future will be used to boot the available Linux port from either the harddrive
or the SDcard available on the different fpga boards.

This port is currently under heavy development but is functional to date.

If you have any questions (or are eager to contribute to this
project), don't hesitate to contact me by email to

Martin.Hofman@mni.thm.de

or join #eco32-linux on irc.quakenet.org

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