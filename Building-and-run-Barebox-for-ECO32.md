### Dependencies
Before building Barebox for ECO32 make sure you have done the following steps:

* Building Binutils for ECO32
* Building at least stage 1 GCC for ECO32

GCC and Binutils are required to build Barebox from source.

### Building Barebox for ECO32

First download the source.

Now from the top-level source directory Barebox can be build with a simple
```
make ARCH=eco32 defconfig
make ARCH=eco32 CROSS_COMPILE=<toolchain prefix>
```
If you want to build a ready to go Barebox partition image that can be loaded by the original ECO32 stage 2 bootloader use
```
make ARCH=eco32 CROSS_COMPILE=<toolchain prefix> barebox.pbootblk
```
If you want to use Barebox as an alternative stage 2 bootloader use
```
make ARCH=eco32 CROSS_COMPILE=<toolchain prefix> barebox.mbootblk
```
instead.

Depending on your chosen target you will get one or more of the following outputs:

* barebox (barebox elf binary)
* barebox.bin (raw binary that can be loaded directly in the simulator)
* barebox.pbootblk (barebox bundled with a partition boot record to use with the original ECO32 stage 2 bootloader)
* barebox.mbootblk (barebox bundled with a stage 1 bootloader that can be used as a alternative stage 2 bootloader)

NOTE: The ECO32 tools currently don't support a stage 2 bootloader bigger than 16KB so Barebox can not be used as a stage 2
bootloader with this tools right now. I hope this will be changed in future since there is no reason to not have bigger ones.

### Running the raw binary
If you compiled barebox into a raw binary it can be loaded and run in the simulator with the following command:
```
eco32sim -m 32 -l <path/to/barebox.bin> -s 2 -t 0 -d <path/to/disk.img> -a 0x01F00000 -i
```

After the simulator started press 'c' and enter to run the simulator

Depending on your configuration of barebox the arguments for the simulator may change.
The above command works for the default configuration of Barebox.