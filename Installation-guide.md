# Dream-Think 0.1.2 Nearb installation guide (only x86_64)

Dream-Think is a minimal source based distro oriented to a niche for alt FHS

Dream-Think contains whit too much minimal things, like:

**Musl**

**LLVM/Clang**

**ToyBox**

**sdhcp**

**eudevd**

**wpa_supplicant**

**gnu grep, gnu awk, gnu gperf**

**Links**

**LibreSSL**

**sbase (i think)**

**Limine**

**cmake**

**bmake**

**SysV**

**Bash**

**and etc**

# **DISK**

This part is too necessary for installing DT, the 1 part u need to do fdisk, cfdisk, gdisk or something on u /dev/sdXY

after that u need to do:

mkfs.vfat -F 32 /dev/sdXY

mkswap /dev/sdbXY

mkfs.ext4 /dev/sdXY

or: mkfs.xfs /dev/sdXY

or or or or or or (I'm freddy fazbear): mkfs.btrfs /dev/sdXY

after that:

mkdir -p /mnt/???

mount /dev/sdXY /mnt/???

cd /mnt/???

links https://github.com/DTMTL/Dream-Think-Project/releases/download/Nearb/Dream-Think-0.1.2-Nearb-basefull-x86_64.tar.xz


tar --numeric-owner -xvpf Dream-Think-0.1.2-Nearb-basefull-x86_64.tar.xz -C /mnt/???

mkdir -p /mnt/???/Think-Boot/Boot/EFI/BOOT

mount /dev/sdXY /mnt/???/Think-Boot/Boot

> **important**: nothing, only use for now on every installation: --numeric-owner

now: go to Exosystem/etc

edit fstab

and would looks like

**# file system                               mount-point       type     options             dump  fsck**
UUID=<UUID_ROOT>   /                 ext4     defaults            1     1
UUID=<UUID_BOOT>                             /Think-Boot/Boot  vfat     umask=0077          0     1
UUID=<UUID_SWAP>   none              swap     pri=1               0     0

# go chroot

mount the virtual system


mkdir -p /mnt/think/{dev,proc,sys,run,tmp}

mount -t devtmpfs devtmpfs /mnt/think/dev

mkdir -p /mnt/think/dev/pts

mount -t devpts devpts /mnt/think/dev/pts

mount -t proc proc /mnt/think/proc

mount -t sysfs sysfs /mnt/think/sys

mount -t tmpfs tmpfs /mnt/think/run


now:

chroot /mnt/think /Exosystem/bin/bash

source /Exosystem/etc/profile

passwd
echo "Dream-Think" > /Exosystem/etc/hostname

now exit from the enviroment

go to /mnt/???/Exosystem/src

tar -xf linux-*.tar.xz

cd linux-7.x.x

now copy u .config, a minimal config is recommend for this step, for doesn't use a initramfs

now do make olddefconfig

after that do: make -j$(nproc)

after compiling: make INSTALL_MOD_PATH=/mnt/???/Exosystem modules_install

if u want do cp -r arch/x86/boot/bzImage /mnt/???/Think-Boot/Boot/vmlinux-7.x.x (old method)

new method: make INSTALL_PATH=/mnt/???/Think-Boot/Boot install

> **note** nothing... if u ar using a internal NVMe/ssd, use: ' BLK_DEV_NVME / SATA_ACHI / USB_STORGE ', 

# installing bootloader (Limine, recommend)

Install on u distro, Limine, when y have it, do:

doas cp /usr/share/limine/BOOTX64.EFI /mnt/think/Think-Boot/Boot/EFI/BOOT/

after that go to /mnt/???/Think-Boot/Boot

make limine.conf whit whatever

'nano, EOF or vi' whatever u want

timeout: 10

/Dream-Think OS 0.1.2
    protocol: linux
    path: boot():/vmlinuz-7.x.x
    cmdline: root=PARTUUID=<ROOT_PARTUUID> rw rootwait init=/Exosystem/sbin/init


after that do:

cd

sync

umount -R /mnt/think

umount /mnt/think/dev/pts /mnt/think/dev /mnt/think/proc /mnt/think/sys /mnt/think/run /mnt/think/Think-Boot/Boot

see yaa in new installation guide (0.2)
