Firts download the source.

Now from the top-level source directory barebox can be build with a simple
```
make ARCH=eco32 defconfig
make ARCH=eco32 CROSS_COMPILE=<toolchain prefix>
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

Barebox uses the Linux Kernels Kconfig to configure features. If one needs to adjust the memory layout or load address for
Barebox one can easy do this with the known ways.