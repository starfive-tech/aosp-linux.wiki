# Android Common Kernel (ACK) Build Guide for JH7110

## Setup build environment

```
$ sudo apt install gcc-riscv64-linux-gnu
```

## Clone the repo

```
$ git clone https://github.com/starfive-tech/aosp-linux.git
```

## Checkout branch

```
$ cd aosp-linux
$ git checkout -b jh7110-android14-6.1-lts -t origin/jh7110-android14-6.1-lts
```

## Merge the defconfig with Android recommended configurations

```
ARCH=riscv scripts/kconfig/merge_config.sh arch/riscv/configs/starfive_visionfive2_defconfig kernel/configs/android-base.config kernel/configs/android-recommended.config
```

## Build Linux kernel image and device tree binary

```
ARCH=riscv CROSS_COMPILE=riscv64-linux-gnu- make Image.gz starfive/jh7110-visionfive-v2.dtb
```