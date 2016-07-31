Getting libraries
-------------------------------

```
mk-sbuild --arch=armhf --debootstrap-mirror=http://archive.raspbian.org/raspbian jessie --debootstrap-no-check-gpg
```

Cross compiling
-----------------------

# Tools

```
https://github.com/raspberrypi/tools
```

# Configure

```
PATH=$PATH:$HOME/src/rpi-tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/bin ../configure --host=arm-linux-gnueabihf --disable-java --disable-python --prefix=/usr/local/arm-linux-gnueabihf
```
