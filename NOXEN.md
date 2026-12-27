# The kernel of NOXEN OS

Linux 7.3.11 for the Samsung Galaxy Tab A 10.1 (2016) LTE, SM-T585, as
[NOXEN OS](https://github.com/Eyad-Ayman/noxen-os) runs it. Branch `noxen/7.3`.

What NOXEN OS adds: the SM-T585's device tree, 1690 MHz for the processor, a
1146 MHz rate for the graphics clock, processor idle states that can start
disabled, a longer time limit for graphics jobs, the update to 7.3.11, two
scheduler values and the configuration.

It stands on Linux and on the Exynos 7870 work of others. Each change keeps the
name of the person who wrote it: see `git log`. GPL-2.0, see `COPYING`.

```sh
make ARCH=arm64 LLVM=1 noxen_gtaxllte_defconfig
make ARCH=arm64 LLVM=1 KCFLAGS=-mcpu=cortex-a53 Image modules dtbs
```
