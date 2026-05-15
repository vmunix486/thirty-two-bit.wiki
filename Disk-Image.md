This is a tutorial on how to make the `root/` directory into a bootable `.img` file that you can use with emulators like 86Box, QEMU, or tiny386.

First off, you want to make the disk image. An easy way to do this is with `dd`.
```
dd if=/dev/zero of=root.img bs=1M count=10
```

After that, you need to partition it. You can use `cfdisk` or `fdisk`, but I'll be using `parted`.
```
parted root.img --script \
    mklabel msdos \
    mkpart primary ext4 1MiB 100% \
    set 1 boot on
```

FIXME