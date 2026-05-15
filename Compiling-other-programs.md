# Top
You may need other things than just busybox, and I get you. So here's how you can install other programs to Thirty Two Bit.

## Bash

First of all, you need to compile the base system by just running `make` in the `src/` directory. After that, you need to run `. env.sh` to set the environment variables. After that, go into `extapps/` and run this command:
```
CC=$CC CFLAGS=$CFLAGS LDFLAGS=$LDFLAGS AR=$AR RANLIB=$RANLIB STRIP=$STRIP SYSROOT=$SYSROOT make bash
```

After that, it will download, configure, compile, and install bash for you. It might fail during install, but the binaries are there and that's enough because it's statically linked.

## Neofetch

Easy. Just go into extapps and run `make neofetch`. Something to note though is that you _will_ need bash to run it.