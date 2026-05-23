This is a tutorial on how to make the `root/` directory into a bootable `.img` file that you can use with emulators like 86Box, QEMU, or tiny386.

First off, you want to make the disk image. An easy way to do this is with `dd`.
```
dd if=/dev/zero of=root.img bs=1M count=100
```

After that, you need to partition it. You can use `cfdisk` or `fdisk`, but I'll be using `parted`.
```
sudo parted root.img --script \
    mklabel msdos \
    mkpart primary ext2 1MiB 100% \
    set 1 boot on
```
Once you are done creating the partition table, you need to mount `root.img` with `losetup`.
```
sudo losetup -Pf root.img
# Find the losetup-ed root.img
sudo losetup -a
```

After you find which `/dev/loopX` device corresponds to `root.img`, format it with `ext4`.
```
# Replace the X with the loop number
sudo mkfs.ext2 /dev/loopXp1
```

After that, you're pretty much home free for now, until the end maybe.
```
sudo mount --mkdir /dev/loopXp1 ./mnt
sudo cp -arv root/* mnt/
```

Next is the tricky part: Installing `extlinux`.
```
cd extapps/
tar xvf ../tars/syslinux.tar.xz
cd ..
sudo extapps/syslinux/sbin/extlinux --install mnt/boot/extlinux/
sudo dd if=extapps/syslinux/usr/share/syslinux/mbr.bin of=/dev/loopX conv=notrunc
```

After that, just umount everything.
```
sync
sudo umount mnt
sudo losetup -d /dev/loopX
```

And then you're done! You can now test it in your favorite x86 emulator, like QEMU, here:
```
qemu-system-i386 -hda root.img -cpu 486 -m 16 -netdev user,id=n1,hostfwd=tcp::8080-:80 -device ne2k_isa,netdev=n1 # everything after -netdev is optional, this is just for if you want to also do httpd forwarding.
```

Update: This might not work depending on the emulator you use and said BIOS in said emulator. QEMU always boots it, but most 86Box 386 machines I've tried don't work. Something I had to do to get it to boot is get the [All in One Boot Floppy](https://archive.org/details/allinonebootfloppy) and boot off of the partition and not the MBR. Just something to beware. If you know why this is, please make an Issue referencing this.

All together, with `loop0`, it looks like this:
```
dd if=/dev/zero of=root.img bs=1M count=100

sudo parted root.img --script \
    mklabel msdos \
    mkpart primary ext2 1MiB 100% \
    set 1 boot on

sudo losetup -Pf root.img
# Find the losetup-ed root.img
sudo losetup -a

# Replace the X with the loop number
sudo mkfs.ext2 /dev/loop0p1

sudo mount --mkdir /dev/loop0p1 ./mnt
sudo cp -arv root/* mnt/

cd extapps/
tar xvf ../tars/syslinux.tar.xz
cd ..
sudo extapps/syslinux/sbin/extlinux --install mnt/boot/extlinux/
sudo dd if=extapps/syslinux/usr/share/syslinux/mbr.bin of=/dev/loop0 conv=notrunc

sync
sudo umount mnt
sudo losetup -d /dev/loop0
```