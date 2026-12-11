Installation guide for Dream Think Linux (BASEFULL)

this a official (and unconcistend) installation guide for Dream-THink Linux (or Dream-Think Linux Unnestable Ussable Version (UUV))

in this guide i gonna guide u for installing Dream-Think...


#     ^DISKS^       #


this part is super necesary for installing Dream-THink Linux (UUV)

in you primary distro use: lsblk -f (or blkid, use whatever u think is correct) and after use fdisk/gdisk/cfdisk

# representation of cfdisk

                                                          Disk: /dev/sda
                                      Size: 223.57 GiB, 240057409536 bytes, 468862128 sectors
                                    Label: gpt, identifier: C36EE5D2-D193-4FD4-BAD8-A2D257F60432

    Device                             Start                  End              Sectors              Size Type
    /dev/sda1                           2048              1845247              1843200              900M EFI System
    /dev/sda2                        1845248              6039551              4194304                2G Linux swap
>>  /dev/sda3                        6039552            468860927            462821376            220.7G Linux filesystem






 ┌────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
 │ Partition UUID: 5A90490E-FD58-4DA2-B23A-64E4FC24CD42                                                                           │
 │ Partition type: Linux filesystem (0FC63DAF-8483-4772-8E79-3D69D8477DE4)                                                        │
 │Filesystem UUID: c9cb5254-7c00-4b45-bcb7-2a5a0695cd95                                                                           │
 │     Filesystem: ext4                                                                                                           │
 │     Mountpoint: / (mounted)                                                                                                    │
 └────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
                         [ Delete ]  [ Resize ]  [  Quit  ]  [  Type  ]  [  Help  ]  [  Write ]  [  Dump  ]


                                                Quit program without writing changes
select delete for the sda u want errase, when u do that on every /dev/sdaY (or /dev/sdXY) make sure to press 

write, if u do on diferent disk, make sure it's not u principal disk.

Installing Dream-Think have 2 consecuences: super stress and heavy head dolor.

make sure to using u favorite file system type

mkfs.ext4 /dev/sdXY
mkfs.xfs /dev/sdXY
mkfs.btrfs /dev/sdXY
(or whatever)

mkfs.vfat -F 32 /dev/sdXY
mkswap /dev/sdXY

after that.

mount /dev/sdXY /mnt/???

cd /mnt/???

links https://github.com/DTMTL/Dream-Think-Project/releases/download/system/Dream-Think-0.1-UUV-BASEFULL-x86_64.tar.xz

(or use the thing u wnat to use, i roccomend to use links, but, if u want to install wit wget or curl, do, but i don't use that for installing .tar.xz/gz)

tar -xJpf Dream-Think-0.1-UUV-BASEFULL-x86_64.tar.xz -C /mnt/???

blkid /dev/sdXY /dev/sdXY /dev/sdXY (and if u have more, put more on this part)

now after this now come to


#    *Installing the system*    #


mkidr -p /mnt/???/Think-Boot/Boot

mkdir -p /mnt/???/Think-Boot/Boot/EFI/BOOT

(for dream-think, i recomend to use limine boot, cus is good for this system, and i do it native)

cp -r /usr/share/limine/BOOTX64.EFI /mnt/???/Think-Boot/Boot/EFI/BOOT/

now for that go to:

cd /mnt/???/Exosystem/

mkdir sources

cd sources

(or just do mkdir -p /mnt/???/Exosystem/sources && cd /mnt/???/Exosystem/sources)

links https://kernel.org
when u do that, MAKE SURE TO DOWNLOAD THE KERNEL, the kernel u want, i reccomend 6.16.67 cus is LTS

if u want, use a modern kernel, but MAKE SURE IT'S COMPATIBLE, i use the 7.3.8on my personal practice, and it works

and before i use the 6.16.67, both works good, but i reccomend the 7.x

tar -xf linux-7.x.x.tar.xz

cd linux-*.x

make localmodconfig

(or ask to you ai what u do need for don't use initramfs, i don't recomend use ai for this step, cus u need what are u doing)

if u want to us the system without initramfs put this

./scripts/config --enable DEVTMPFS
./scripts/config --enable DEVTMPFS_MOUNT
./scripts/config --enable BLK_DEV_SD
./scripts/config --enable SATA_AHCI
./scripts/config --enable BLK_DEV_NVME
./scripts/config --enable USB_SUPPORT
./scripts/config --enable USB_XHCI_HCD
./scripts/config --enable USB_EHCI_HCD
./scripts/config --enable USB_STORAGE
./scripts/config --enable USB_UAS


# Choose a *_FS u need, depends u FS, use a one of this

./scripts/config --enable EXT4_FS       # For ext4
./scripts/config --enable BTRFS_FS      # For btrfs
./scripts/config --enable XFS_FS        # For xfs
./scripts/config --enable F2FS_FS       # For f2fs
./scripts/config --enable JFS_FS        # For jfs
./scripts/config --enable REISERFS_FS   # For reiserfs (older kernels only)

# Note: ZFS is OUT OF HERE... cuz needs initramfs and OpenZFS/DKMS, soo, that step need a external configuration

./scripts/config --enable VFAT_FS
./scripts/config --enable NLS_CODEPAGE_437
./scripts/config --enable NLS_ISO8859_1
./scripts/config --enable SYSFB_SIMPLEFB
./scripts/config --enable DRM_FBDEV_EMULATION
./scripts/config --disable FRAMEBUFFER_CONSOLE_DEFERRED_TAKEOVER

make olddefconfig


make menuconfig

(configure the things u want)

make (or put make -j2 or more)

two things U NED TO DON'T DO

DON'T DO make modules_install AND DON'T DO make install, but, i don't kenow what of this two u do need if u want initramfs

do this

make INSTALL_MOD_PATH=/mnt/???/Exosystem modules_install

but DON'T USE make install, that make install u kernel in the host and don't on u future experimental system

after that (excluiding make modules_install) do this for saving u kernel

cp -r arch/x86/boot/bzImage /mnt/???/Think-Boot/Boot/vmlinuz-7.x.x

now do cd ../../..

go to /mnt/???/Exosystem/etc

do nano (or EOF) fstab

and put someting like that (the original fstab of .tar.xz is old fstab)


PARTUUID=b9e27f15-fc14-44ba-ac22-b870b3e87f3e           /Think-Boot/Boot                vfat            umask=0077,tz=UTC       0 2
PARTUUID=5a90490e-fd58-4da2-b23a-64e4fc24cd42           /               ext4            defaults,noatime                0 1
PARTUUID=757553f5-5181-48e4-bc83-a100430e08da           none            swap            sw              0 0

when u do that go again to Think-Boot/Boot

configure limine.conf, and put someting like this

timeout: 15

/Dream-Think OS (Linux 7.3.8)
*    protocol: linux
*    path: boot():/vmlinuz-7.x.x
*    resolution: 1024x768
*    cmdline: root=PARTUUID=PARTUUID_UID_UUID rw init=/Exosystem/sbin/init rootwait loglevel=7

(don't copy and paste this part, or limine dosen't boot)

(if u are a extremedly dumb, do "chroot /mnt/??? /Exosystem/bin/bash" and whe u are in chroot, do "source /Exosystem/etc/profile")

before for ABSOLUTELY DOING OTHER THINGS

make passwd root

and put u passwd

if u are lazy for that

do that bro, i put a password for root before but, the password is literally a joke

so im NOT remind that

now do cd /

do sync

do umount -R /mnt/??? (or the directory u put)

do reboot

make sure the system it works, if do not works, make a pull request and in someting moment i fix that

if the wifi dosen't works, it's my error

i gonna fix ir on the 0.2 or 0.1.1 fix

