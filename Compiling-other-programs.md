# Top
You may need other things than just busybox, and I get you. So here's how you can install other programs to Thirty Two Bit.

## Bash

First of all, you need to compile the base system by just running `make` in the `src/` directory. After that, you need to run `. env.sh` to set the environment variables. After that, go into `extapps/` and run this command:
```
make bash
```

After that, it will download, configure, compile, and install bash for you. It might fail during install, but the binaries are there and that's enough because it's statically linked.

## coolmath

No, not CoolMath Games, coolmath. A project I made where it's a bunch of small, easy C89 programs that can run on anything with a C compiler.
```
make coolmath
```
Then the binaries will be installed to `usr/games/bin` in `root/`.

## nixgames

Basic but classic UNIX games from 2.11BSD. Just run
```
make nixgames
```
After that, the binaries will be in the same place as coolmath, in `usr/games/bin`.

## 8086tiny

8086tiny is a very small IBM PC-XT emulator, written in C99. Due to being small and simple, it is very portable, even more so due to the fact that it does not actually need graphics at all, and can run on a terminal perfectly fine, if you only want text-based graphics that is.

NOTE: To quit 8086tiny, just run `quitemu.com` found in the root of the default FreeDOS diskette.

Just run
```
make 8086tiny
```
and it will compile and install. After it's done installing, the files will be in `usr/8086tiny/`.

## Bad Apple

Yes, really. You can play Bad Apple on this. Just do
```
make badapple
```
and it will install it.

NOTE: Installing this adds 4 megabytes to the hard drive.

**!!!   EPILEPSY WARNING  !!!**<br>
**!!! USE AT YOUR OWN RISK!!!**