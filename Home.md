## Useful links:

* Step by step of the work done to get B2G to boot on the N6: https://github.com/Phoxygen/B2G/issues/1
* how to build Android AOSP for the Nexus4: http://nosemaj.org/build-android-4-3-nexus-4
* how to build Android AOSP for the Nexus5: http://nosemaj.org/howto-build-android-kitkat-nexus-5

## Building Kernel:
### Source:
```
git://codeaurora.org/kernel/msm.git (android-msm-shamu-3.10-lollipop-mr1 branch)
```
([msm = Android + Qualcomm customization](https://www.codeaurora.org/projects/all-active-projects/android-msm) )

### Toolchain:
```
https://android.googlesource.com/platform/prebuilts/gcc/linux-x86/arm/arm-eabi-4.8/+/android-5.1.0_r1
```

### Commands:
```
cp shamu_defconfig msm/arch/arm/configs/
export PATH=$PATH_TO_TOOLCHAIN/bin:$PATH
export ARCH=arm
export SUBARCH=arm
export CROSS_COMPILE=arm-eabi-
make shamu_defconfig
make zImage-dtb
```
