# RISC-V QEMU Kernel & BusyBox Bring-Up

### Host Prerequisites

Install QEMU (which supplies `qemu-system-riscv64` via `qemu-system-misc`), kernel build utilities, and the RISC-V GNU cross-compiler on a Debian/Ubuntu host.
```bash
sudo apt update && sudo apt install -y \
  build-essential qemu-system-x86 qemu-system-arm qemu-system-misc \
  gdb git bc bison flex libssl-dev libelf-dev \
  gcc-riscv64-linux-gnu
```
__Verification:__ command -v qemu-system-riscv64 riscv64-linux-gnu-gcc prints both binary paths and exits with 0

## Build the Linux Kernel
Clone a shallow copy of mainline Linux into `$HOME/kernel-dev/linux`, generate the default RISC-V configuration, and compile `Image`.
```bash
mkdir -p "$HOME/kernel-dev"
git clone --depth 1 https://github.com/torvalds/linux.git "$HOME/kernel-dev/linux"
cd "$HOME/kernel-dev/linux"

make ARCH=riscv CROSS_COMPILE=riscv64-linux-gnu- defconfig
make ARCH=riscv CROSS_COMPILE=riscv64-linux-gnu- -j"$(nproc)"
```
__Verification:__ arch/riscv/boot/Image exists and file arch/riscv/boot/Image reports a RISC-V kernel image.

## Build BusyBox
Clone BusyBox into `$HOME/kernel-dev/busybox`, generate a baseline `.config`, and customize it for static linking. Unlike Kbuild for the Linux kernel, BusyBox's `defconfig` does not rely on `ARCH=riscv—CROSS_COMPILE` drives the target architecture.
```bash
git clone --depth 1 https://git.busybox.net/busybox "$HOME/kernel-dev/busybox"
cd "$HOME/kernel-dev/busybox"

make CROSS_COMPILE=riscv64-linux-gnu- defconfig
make CROSS_COMPILE=riscv64-linux-gnu- menuconfig

# Enable Static lib
# **Settings → Build Options**, and enable **Build static binary (no shared libs)**
# Disable tc: for compilation errors
# **Networking Utilities** → uncheck **tc**
```

### Configuration Changes in menuconfig
1. Settings → Build Options: Enable Build static binary (no shared libs) (`CONFIG_STATIC=y`) so the `initramfs` needs no shared C library at runtime.
1. Networking Utilities: Uncheck tc (`CONFIG_TC` off) to avoid toolchain/header build errors on older glibc targets.

Compile and stage the applets into `_install`:
```bash
make CROSS_COMPILE=riscv64-linux-gnu- -j"$(nproc)"
make CROSS_COMPILE=riscv64-linux-gnu- CONFIG_PREFIX=./_install install
```

__Verification:__ file `./_install/bin/busybox` reports `ELF 64-bit LSB executable, UCB RISC-V` and `statically linked`.

## Assemble the initramfs
Populate a staging root filesystem from BusyBox's `_install` tree, create standard mount points, add a minimal PID 1 `/init` script, and compress the archive as a `newc cpio.gz` image.
```bash
mkdir -p "$HOME/kernel-dev/rootfs"
cd "$HOME/kernel-dev/rootfs"
rm -rf ./*
cp -av ../busybox/_install/* .
mkdir -p proc sys dev

cat << 'EOF' > init
#!/bin/sh
mount -t proc none /proc
mount -t sysfs none /sys
mount -t devtmpfs none /dev 2>/dev/null || true
echo "Welcome to custom Linux kernel development!"
exec /bin/sh
EOF

chmod +x init
find . -print0 | cpio --null -ov --format=newc | gzip -9 > "$HOME/kernel-dev/riscv-initramfs.cpio.gz"
```
__Verification:__ gzip -t "$HOME/kernel-dev/riscv-initramfs.cpio.gz" exits with 0.

## Boot in QEMU
Launch QEMU's `virt` platform with serial-only output (`-nographic`), pointing `-kernel` at the built `Image` and `-initrd` at the packed `initramfs`.

```bash
cd "$HOME/kernel-dev"
qemu-system-riscv64 \
  -machine virt \
  -nographic \
  -kernel ./linux/arch/riscv/boot/Image \
  -initrd ./riscv-initramfs.cpio.gz \
  -append "console=ttyS0 rdinit=/init"
```
__Verification:__ Serial output prints the boot banner and `Welcome to custom Linux kernel development!`, then drops into `/bin/sh`. Press `Ctrl-a`, then `x`, to quit QEMU.
