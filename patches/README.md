# Patches outside the device tree

LineageOS 24.0 on the OnePlus 3/3T with the Linux 4.14 kernel needs these
changes in the Android sources. Apply them from the top of the tree:

    for p in build/soong system/core system/vold; do
        git -C $p am $PWD/device/oneplus/oneplus3/patches/$p/*.patch
    done

Kernel: `android_kernel_oneplus_msm8996`, branch `op3-24.0`, in
`kernel/oneplus/msm8996`. Vendor: `proprietary_vendor_oneplus`, branch
`lineage-24.0`, in `vendor/oneplus`.

The kernel is built with clang r536225 and the GCC 4.9 binutils, which
LineageOS 24.0 does not ship. `BoardConfig.mk` takes them from a LineageOS
22.2 tree in `~/los22`; change `OP3_KCLANG`, `OP3_KGCC64` and `OP3_KGCC32`
if yours is somewhere else.
