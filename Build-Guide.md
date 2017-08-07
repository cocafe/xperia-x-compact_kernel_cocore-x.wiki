### 1. Get Source, Required Utilities

- Source
  1. Get proper opensource tarball from [Sony Mobile Developer World](https://developer.sonymobile.com/downloads/all-downloads/)
  2. Clone this repo
     > git clone https://github.com/cocafe/xperia-x-compact_kernel_cocore-x.git

- Utility
  1. Get [mkbootimg](https://github.com/cocafe/mkbootimg) for boot.img generation.
  2. Get [mkbootfs](https://github.com/cocafe/mkbootfs-my) for packing ramdisk files.
  3. Execute **make** to compile these two utilities

- Toolchain
  1. UBERTC's [aarch64-linux-android-4.9-kernel](https://bitbucket.org/UBERTC/aarch64-linux-android-4.9-kernel/downloads/)
  2. Google Pre-built Toolchians [aarch64-linux-android-4.9](https://android.googlesource.com/platform/prebuilts/gcc/linux-x86/aarch64/aarch64-linux-android-4.9/)
  3. [Linaro Optimized Toolchains](https://releases.linaro.org/components/toolchain/binaries/)

### 2. Generate Configs

- Default Configs

  + Xperia X F5121/5122             suzu_diffconfig
  + Xperia X Compact F5321          kugo_diffconfig
  + Base diffconfig                 common_diffconfig
  + Base defconfig                  msm-perf_defconfig

- Generate Defconfig

  1. cd kernel source directory
  2. export ARCH=arm64
  3. export KBUILD_DIFFCONFIG=kugo_diffconfig
  4. make msm-perf_defconfig
  5. **.config** in kernel source directory is the genreated defconfig file, you can put into *arch/arm64/configs*

### 3. Build Kernel

  1. export ARCH=arm64
  2. export CROSS_COMPILE=*PATH_TO_TOOLCHAIN_PREFIX*
     > export CROSS_COMPILE="/home/cocafe/android/toolchain/UBERTC-aarch64-linux-android-4.9-kernel/bin/aarch64-linux-android-"
  3. make *defconfig*
     > make cocore-x_defconfig
  4. make -j *NUMBER_OF_CPU_THREADS*
     > make -j32
  5. After compliation, if *arch/arm64/boot/Image-dtb* exists, the build is successful.

### 4. Generate Ramdisk

  1. Prepare Ramdisk Files
     1. Extract stock ramdisk.gz from *stock kernel in firmware package* via **Elf Extractor** in Flashtool.
     2. Extract ramdisk.gz from other kernel via *unpackbootimg*
     3. My ramdisk files
        > git clone https://github.com/cocafe/cocore-x-ramdisk.git

  2. Generate ramdisk.cpio
     > mkbootfs *PATH_TO_RAMDISK_ROOT* > ramdisk.cpio

  3. Generate ramdisk.img
     ramdisk.img is a compressed ramdisk.cpio. 
     Kernel-side support is defined in *CONFIG_RD_xxx*.
     > gzip -c ramdisk.cpio > ramdisk.img

### 5. Assembly Kernel

  1. Generate boot.img with *mkbootimg*
     > mkbootimg \
      --kernel out/arch/arm64/boot/Image.gz-dtb \
      --ramdisk ramdisk.img \
      --cmdline "androidboot.hardware=qcom msm_rtb.filter=0x237 ehci-hcd.park=3 androidboot.bootdevice=7824900.sdhci lpm_levels.sleep_disabled=1 zram.backend=z3fold earlyprintk" \
      --base 0x20000000 \
      --pagesize 2048 \
      --ramdisk_offset 0x02000000 \
      --tags_offset 0x01E00000 \
      --output boot.img

### 6. Flash Kernel

  1. fastboot
     1. Boot Kernel Only
        > fastboot boot boot.img
     2. Flash Kernel
        > fastboot flash boot boot.img
  2. dd (*root permission required*)
     > \# Push your boot.img to device first \
     > dd if=boot.img of=/dev/block/bootdevice/by-name/boot

### 7. Notice

  1. If you build kernel from stock opensource without any modification, it probably won't boot the system properly.
  2. To boot stock ROM, you need to disable DM-VERITY, disable selinux in defconfig and [a trick](https://github.com/cocafe/xperia-x-compact_kernel_cocore-x/commit/08f5feae1623ec421c53e5e1431a72657759d860), disable MODULE_SIG_FORCE in kernel. Disable check on /system in fstab of ramdisk. Check my commit history for details.